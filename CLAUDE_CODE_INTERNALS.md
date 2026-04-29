# Claude Code 内部实现原理（通过 claw-code 源码解析）

> 本文通过阅读 claw-code 的 Rust 实现，逆向拆解 Claude Code 的核心实现原理。
> 目标：理解**每一层是怎么工作的**，不只是"做了什么"，而是"怎么做的"。

---

## 一、整体工作原理（一句话版）

Claude Code 本质上是一个 **REPL 循环**：读入用户输入 → 拼装完整的 messages 数组 → 发给 LLM API → 流式渲染响应 → 如果 LLM 要调工具就执行工具 → 把工具结果拼回 messages → 再发给 LLM → 循环直到 LLM 不再调工具。

LLM 本身**没有状态**，每次请求都带全部历史。

---

## 二、System Prompt 是怎么拼出来的

每次发给 LLM 的请求，除了 messages 还有 system prompt。这个 prompt 不是写死的，是**动态拼装**的。

### 拼装顺序（共 11 个 Section）

```
1. 角色定义        "You are an interactive agent..."
2. 输出风格        （用户自定义的输出风格，可选）
3. 行为规则        6 条硬编码规则（工具执行、安全、hooks）
4. 任务执行规则    6 条关于代码修改的原则
5. 操作注意事项    可逆性、影响范围的提醒
6. 动态边界标记    "__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__"
7. 环境信息        模型名、工作目录、日期、操作系统
8. 项目上下文      git status、git diff、最近 5 条 commit
9. 指令文件        CLAUDE.md 的内容（从根目录向上搜索）
10. 配置信息       从 settings.json 提取的配置
11. 附加内容       其他动态注入的内容
```

### CLAUDE.md 的发现算法

```
从当前目录开始，向上遍历到文件系统根目录
收集所有路径，反转（从根到叶子）
对每个目录，按顺序检查:
  - CLAUDE.md
  - CLAUDE.local.md
  - .claw/CLAUDE.md
  - .claw/instructions.md
```

所以你在 `~/project/src/components/` 下运行时，它会加载：
```
/home/user/CLAUDE.md              ← 用户级
/home/user/.claw/CLAUDE.md        ← 用户级（.claw 目录下）
/home/user/project/CLAUDE.md      ← 项目级
/home/user/project/.claw/CLAUDE.md
/home/user/project/src/CLAUDE.md  ← 可选，更细粒度
```

**去重策略**：按内容哈希去重（不是按路径），内容相同的 CLAUDE.md 只保留一份。

**大小限制**：单个文件最多 4,000 字符，总计最多 12,000 字符，超出截断并标注 `[truncated]`。

### Git 上下文怎么拿

```bash
# git status
git --no-optional-locks status --short --branch

# git diff（staged + unstaged）
git diff --cached
git diff
```

直接调 git 命令，解析 stdout。

---

## 三、对话循环的核心实现

### 3.1 一次用户输入的完整生命周期

```rust
// 伪代码，展示核心逻辑
fn run_turn(user_input: &str) -> TurnSummary {
    // 1. 用户消息入栈
    session.push_user_text(user_input);

    loop {
        // 2. 构建请求：system_prompt + 完整 messages 历史
        let request = ApiRequest {
            system_prompt: build_system_prompt(),
            messages: session.messages.clone(),  // 全量历史
        };

        // 3. 流式调用 LLM
        let stream = api_client.stream(request);
        let assistant_msg = build_assistant_message(stream).await;

        // 4. AI 回复入栈
        session.push_message(assistant_msg.clone());

        // 5. 检查有没有工具调用
        let tool_uses = extract_tool_uses(&assistant_msg);
        if tool_uses.is_empty() {
            break;  // 没有工具调用 → 本轮结束
        }

        // 6. 逐个执行工具
        for tool in tool_uses {
            let result = execute_tool(tool.name, tool.input);
            // 工具结果入栈（以 Tool 角色的消息）
            session.push_message(ToolResult {
                tool_use_id: tool.id,
                output: result,
            });
        }

        // 7. 回到 loop 顶部，把包含工具结果的新 messages 再发给 LLM
    }

    // 8. 自动压缩检查
    maybe_auto_compact(&mut session);
}
```

### 3.2 消息的数据结构

```rust
// 每条消息
struct ConversationMessage {
    role: MessageRole,       // System | User | Assistant | Tool
    blocks: Vec<ContentBlock>,
    usage: Option<TokenUsage>,
}

// 内容块（一条消息里可以有多种块）
enum ContentBlock {
    Text { text: String },
    ToolUse { id: String, name: String, input: Value },
    ToolResult { tool_use_id: String, tool_name: String, output: String, is_error: bool },
}
```

一次完整的对话，messages 数组长这样：

```
[
  { role: User,      blocks: [Text("帮我读 main.rs")] },
  { role: Assistant,  blocks: [ToolUse{id:"tu_1", name:"read_file", input:{path:"main.rs"}}] },
  { role: Tool,       blocks: [ToolResult{tool_use_id:"tu_1", output:"fn main() {...}"}] },
  { role: Assistant,  blocks: [Text("这是 main.rs 的内容：...")] },
  { role: User,      blocks: [Text("把函数名改成 my_func")] },
  { role: Assistant,  blocks: [ToolUse{id:"tu_2", name:"edit_file", input:{...}}] },
  { role: Tool,       blocks: [ToolResult{tool_use_id:"tu_2", output:"编辑成功"}] },
  { role: Assistant,  blocks: [Text("已修改完成")] },
]
```

**每次 API 调用，这整个数组都完整发送。**

---

## 四、LLM API 调用的实现

### 4.1 请求构建

```
POST https://api.anthropic.com/v1/messages
Headers:
  content-type: application/json
  x-api-key: sk-ant-xxxxx                    ← 从 ANTHROPIC_API_KEY 环境变量读
  anthropic-version: 2023-06-01

Body:
{
  "model": "claude-opus-4-6",
  "max_tokens": 16384,
  "stream": true,
  "system": "You are an interactive agent...",   ← system prompt
  "messages": [...],                             ← 完整对话历史
  "tools": [...]                                 ← 可用工具的 JSON Schema
}
```

认证凭据的查找顺序：
```
1. ANTHROPIC_API_KEY 环境变量
2. .env 文件中的 ANTHROPIC_API_KEY
3. ANTHROPIC_AUTH_TOKEN 环境变量（Bearer Token）
4. OAuth 保存的 token（从磁盘读取，过期则自动刷新）
```

### 4.2 SSE 流式解析

API 返回的是 **Server-Sent Events** 格式：

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_xxx","model":"claude-opus-4-6"}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"好"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"的"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_stop
data: {"type":"message_stop"}
```

解析器的工作方式：
```
1. 从 HTTP 响应体逐块读取字节
2. 喂给 SseParser，它维护一个 buffer
3. 在 buffer 中找 "\n\n" 分隔符来切割完整的 SSE 帧
4. 解析每帧的 event: 和 data: 行
5. 将 data 反序列化为 StreamEvent 枚举
6. 放入待消费队列，逐个返回给上层
```

### 4.3 重试机制

```
最大重试次数: 8
初始退避: 1s
最大退避: 128s
退避策略: 指数退避 + 随机抖动

可重试的状态码: 408, 409, 429, 500, 502, 503, 504

抖动算法: 基于 splitmix64 哈希的伪随机数
  seed = 纳秒时间戳 + 进程级递增计数器
  jitter = splitmix64(seed) % (base_delay + 1)
  actual_delay = base_delay + jitter
```

---

## 五、流式渲染（终端里看到的效果）

### 5.1 Markdown 增量渲染

LLM 的文本是流式到达的，但 Markdown 不能渲染一半（比如代码块 ` ``` ` 开了但没关）。

**解决方案：找安全的渲染边界**

```
积累接收到的文本
  ↓
逐行扫描，跟踪是否在代码块内（匹配 ``` 开闭）
  ↓
找到安全边界时：
  - 空行（段落分隔）且不在代码块内 → 可以渲染
  - 代码块的关闭行 → 可以渲染
  ↓
将已确认的文本 pulldown-cmark 解析 → syntect 语法高亮 → ANSI 输出到终端
  ↓
未确认的继续积累
```

这就是为什么你在终端里看到文本是一段一段"蹦出来"的，而不是逐字符。

### 5.2 工具调用的显示

当 LLM 的工具调用 JSON 完整到达后（工具输入是增量 JSON，逐块拼接），才显示工具调用框：

```
╭─ edit_file ────────────────────────────╮
│ 📝 Editing src/main.rs                  │
│ - old: fn main() {                      │
│ + new: fn my_func() {                   │
╰────────────────────────────────────────╯
```

不同工具的显示格式不同：
- `bash` → 显示命令内容
- `read_file` → "📄 Reading {path}..."
- `write_file` → "✏️ Writing {path} (N lines)"
- `edit_file` → 显示 old/new diff

### 5.3 Spinner 动画

```
10 个 braille 字符: ⠋ ⠙ ⠹ ⠸ ⠼ ⠴ ⠦ ⠧ ⠇ ⠏
每次 tick 递增 frame_index，取 frame_index % 10
用 crossterm 在当前行原地覆盖:
  SavePosition → 移到行首 → 清行 → 输出 → RestorePosition
```

---

## 六、工具系统的实现

### 6.1 工具是怎么定义给 LLM 的

每个工具是一个 JSON Schema 对象，放在 API 请求的 `tools` 字段里：

```json
{
  "name": "edit_file",
  "description": "Performs exact string replacements in files...",
  "input_schema": {
    "type": "object",
    "properties": {
      "file_path": { "type": "string", "description": "绝对路径" },
      "old_string": { "type": "string", "description": "要替换的文本" },
      "new_string": { "type": "string", "description": "替换后的文本" },
      "replace_all": { "type": "boolean", "description": "是否替换所有" }
    },
    "required": ["file_path", "old_string", "new_string"],
    "additionalProperties": false
  }
}
```

LLM 看到 `tools` 数组后，在需要调工具时返回一个 `tool_use` content block：
```json
{
  "type": "tool_use",
  "id": "toolu_xxx",
  "name": "edit_file",
  "input": {
    "file_path": "/home/user/main.rs",
    "old_string": "fn main()",
    "new_string": "fn my_func()"
  }
}
```

### 6.2 工具注册表的组合

```
GlobalToolRegistry
  ├── 内置工具 (mvp_tool_specs)     ← 37 个，编译时确定的静态列表
  ├── 插件工具 (plugin_tools)       ← 运行时从 plugin.json 加载
  └── 运行时工具 (runtime_tools)    ← MCP 服务器动态注册

注册时检查名称冲突 → 有冲突直接拒绝
```

### 6.3 edit_file 的实现细节

这是 Claude Code 最核心的工具之一：

```
1. 路径规范化
   相对路径 → 拼接 current_dir → canonicalize（解析符号链接和 ..）

2. 读原文件
   fs::read_to_string(path)

3. 校验
   - old_string == new_string → 报错
   - old_string 不在文件中 → 报错

4. 替换
   - replace_all=false → str::replacen(old, new, 1)  // 只替换第一个
   - replace_all=true  → str::replace(old, new)       // 替换所有

5. 写回
   fs::write(path, updated_content)

6. 生成 patch（给 LLM 看的）
   老内容每行前加 "-"，新内容每行前加 "+"
```

关键点：**纯字符串精确匹配**，不是正则，不是行号。所以 LLM 必须给出文件中确实存在的精确文本。

### 6.4 read_file 的实现细节

```
1. 路径规范化 + 工作区边界检查
   resolved_path 必须在工作区内（防路径穿越）

2. 大小检查
   文件 > 10MB → 拒绝

3. 二进制检测
   读前 8192 字节，检查是否包含 0x00 (NUL byte)
   有 NUL → 判定为二进制文件 → 拒绝

4. 读取 + 分页
   支持 offset（起始行）和 limit（行数）
   返回: 文件内容 + 起始行号 + 总行数
```

### 6.5 bash 执行的实现

```
1. 判断前台/后台
   - run_in_background=true → spawn 子进程，立即返回 task_id
   - run_in_background=false → 阻塞等待

2. 构建命令
   Linux 有沙箱: unshare --user --mount --ipc --pid --uts --fork sh -lc "{cmd}"
   无沙箱:      sh -lc "{cmd}"

3. 超时控制
   timeout 参数（毫秒），超时返回 interrupted=true

4. 输出截断
   stdout/stderr 各限制 16KB
   超出截断 + 追加 "[output truncated -- exceeded 16384 bytes]"
```

### 6.6 glob 和 grep

```
glob_search:
  - 支持花括号展开: *.{rs,toml} → ["*.rs", "*.toml"]
  - 结果按修改时间排序（最新的在前）
  - 最多 100 个结果
  - 用 glob crate 实现

grep_search:
  - 用 regex crate 做正则匹配
  - 用 walkdir crate 遍历目录树
  - 三种输出模式: files_with_matches / content / count
  - content 模式支持上下文行 (-A/-B/-C)
  - 默认最多 250 个结果
```

---

## 七、权限系统的实现

### 7.1 权限层级

```
ReadOnly(0) < WorkspaceWrite(1) < DangerFullAccess(2) < Prompt(3) < Allow(4)

工具声明的权限需求 vs 用户设置的当前模式:
  read_file 需要 ReadOnly     → 任何模式下都允许
  edit_file 需要 WorkspaceWrite → ReadOnly 模式下拒绝
  bash 需要 DangerFullAccess   → 只有 DangerFullAccess 及以上才允许
```

### 7.2 权限判定流程（6 步）

```
收到工具调用请求 (tool_name, input)
  │
  ├─ Step 1: 检查 deny 规则
  │   deny 规则优先级最高，匹配即拒绝，不可覆盖
  │
  ├─ Step 2: 检查 Hook 覆盖
  │   PreToolUse Hook 可以返回 Allow/Deny/Ask
  │   但 Deny Hook 仍然不能覆盖 deny 规则
  │
  ├─ Step 3: 检查 ask 规则
  │   ask 规则强制弹出确认提示，即使用户模式本该允许
  │   例如: "Bash(rm *)" → 即使 DangerFullAccess 也需要确认
  │
  ├─ Step 4: 模式比较
  │   current_mode >= required_mode → 允许
  │
  ├─ Step 5: 升级提示
  │   WorkspaceWrite 模式 + DangerFullAccess 工具 → 弹确认
  │
  └─ Step 6: 兜底拒绝
```

### 7.3 规则格式

```
格式: "ToolName(pattern)"

示例:
  "Bash(npm run *)"     → Bash 工具，命令以 "npm run " 开头的允许
  "Bash(rm -rf *)"      → 匹配 rm -rf 开头的命令
  "Read(*)"             → 读操作全部允许
  "Write(/etc/*)"       → 只允许写 /etc 下的文件

匹配模式:
  *        → 匹配一切
  prefix:* → 前缀匹配
  exact    → 精确匹配
```

### 7.4 从工具输入中提取匹配主体

```rust
// 从 JSON input 中提取要匹配的字符串
// 按优先级查找第一个存在的 key:
//   command → path → file_path → filePath → notebook_path → url → pattern → code → message
fn extract_permission_subject(input: &Value) -> String {
    if let Some(obj) = input.as_object() {
        for key in ["command", "path", "file_path", ...] {
            if let Some(v) = obj.get(key).and_then(|v| v.as_str()) {
                return v.to_string();
            }
        }
    }
    input.to_string()  // 兜底：整个 input 的字符串表示
}
```

所以 `Bash(npm run *)` 这个规则，会用 `npm run build` 去 **匹配 input 中的 `command` 字段**。

---

## 八、会话压缩的实现

当对话历史太长（累积 input_tokens ≥ 100,000），触发自动压缩：

```
压缩前:
  messages: [msg1, msg2, ..., msg100]

Step 1: 确定保留边界
  保留最近 4 条消息，其余为"可压缩区"

Step 2: 工具调用边界保护
  如果保留区的第一条是 ToolResult，
  回溯把对应的 Assistant(ToolUse) 也纳入保留区
  （防止孤立的 ToolResult 导致 API 400 错误）

Step 3: 生成摘要
  把被移除的消息总结成结构化文本：
  - 讨论了什么
  - 用了哪些工具
  - 最近的用户请求（最多 3 条）
  - 待办事项
  - 涉及的关键文件
  - 关键时间线

Step 4: 替换
  messages = [System(摘要), ...保留的最近4条]
```

---

## 九、配置的分层合并

### 文件发现（5 个来源）

```
优先级从低到高:
  $HOME/.claw.json                        ← 用户遗留格式
  $HOME/.claw/settings.json               ← 用户现代格式
  $CWD/.claw.json                         ← 项目遗留格式
  $CWD/.claw/settings.json                ← 项目现代格式
  $CWD/.claw/settings.local.json          ← 本地覆盖
```

### 合并规则

```rust
// 递归深度合并
fn deep_merge(target, source) {
    for (key, value) in source {
        match (target[key], value) {
            // 两边都是 Object → 递归合并
            (Object(existing), Object(incoming)) => deep_merge(existing, incoming),
            // 其他情况 → 后者覆盖前者
            _ => target[key] = value,
        }
    }
}
```

这意味着：
- `env` 这种嵌套对象：用户的 `env.A=1` + 项目的 `env.B=2` → 合并后 `env={A:1, B:2}`
- `model` 这种标量：项目的 `"opus"` 覆盖用户的 `"sonnet"`
- `permissions.allow` 这种数组：**整体替换**，不是追加

---

## 十、MCP 工具的通信机制

MCP 服务器是独立子进程，通过 **stdin/stdout** 通信，协议是 **JSON-RPC 2.0**：

```
claw 进程                           MCP Server 子进程
    │                                      │
    │──── initialize (JSON-RPC) ──────────►│
    │◄─── initialize result ──────────────│
    │                                      │
    │──── tools/list (JSON-RPC) ─────────►│  ← 发现可用工具
    │◄─── [{name:"db_query", ...}] ──────│
    │                                      │
    │  （用户触发工具调用）                   │
    │──── tools/call (JSON-RPC) ─────────►│  ← 执行工具
    │     {name:"db_query",                │
    │      arguments:{sql:"SELECT 1"}}     │
    │◄─── {result: [{1}]} ────────────────│
    │                                      │
    │  （会话结束）                          │
    │──── shutdown ──────────────────────►│
```

MCP 工具会动态注册到 GlobalToolRegistry，和内置工具一起暴露给 LLM。

---

## 十一、关键实现细节总结

### 你在 Claude Code 里看到的每个现象对应的实现

| 你看到的 | 实现原理 |
|---------|---------|
| 开头一段角色说明 | System Prompt Section 1-5，硬编码 |
| Claude 知道你的项目结构 | System Prompt 里的 git status + CLAUDE.md |
| 回复一段段蹦出来 | MarkdownStreamState 找安全边界再渲染 |
| 工具调用显示框 | 工具输入 JSON 完整后才渲染 format_tool_call_start() |
| 编辑失败 "old_string not found" | edit_file 的精确字符串匹配 `str::contains()` |
| 代码有语法高亮 | syntect 库，base16-ocean.dark 主题 |
| 有些操作要确认 | 权限 Step 5 的升级提示 |
| 对话太长自动变快了 | 压缩机制把老消息替换成摘要 |
| 重启后对话还在 | JSONL 文件持久化，恢复时逐行反序列化 |
| `--model opus` 生效 | resolve_model_alias() 查别名表 |
| API 报错自动重试 | 8 次指数退避 + 随机抖动 |
| 大文件拒绝读取 | 10MB 限制 + 二进制 NUL byte 检测 |

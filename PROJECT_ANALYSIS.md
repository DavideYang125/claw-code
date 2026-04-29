# Claw Code 项目深度解读

> 本文档从功能、架构、设计、流程等维度全面剖析 `claw-code` 项目，帮助快速建立对项目的系统性认知。

---

## 一、项目定位

**Claw Code** 是一个用 Rust 编写的**对话式 AI 编程助手 CLI 工具**（二进制名称 `claw`），功能上对标 Claude Code，但独立于 Anthropic。

核心价值：
- **多模型支持**：可接入 Anthropic、xAI、OpenAI、阿里 DashScope、本地模型（Ollama/vLLM）
- **工具执行框架**：内置 40+ 工具（文件读写、Bash、Grep、Glob、Web 搜索等）
- **插件系统**：支持 MCP 协议的外部工具服务
- **会话持久化**：对话历史以 JSONL 格式保存，支持恢复
- **权限模型**：多层权限控制，保护工作区安全

---

## 二、系统架构总览

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLI 层 (rusty-claude-cli)               │
│  main.rs: 参数解析 → CliAction 分发 → REPL / One-shot           │
│  终端渲染: TerminalRenderer (crossterm + syntect + pulldown-cmark)│
├─────────────────────────────────────────────────────────────────┤
│                        命令层 (commands)                         │
│  30+ 斜杠命令: /help, /status, /model, /compact, /doctor ...    │
├─────────────────────────────────────────────────────────────────┤
│                        运行时层 (runtime)                        │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │ 会话管理  │ │ 权限系统  │ │ 配置加载  │ │ Prompt 组装       │  │
│  │ session  │ │permission│ │ config   │ │ system_prompt     │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │ MCP 客户端│ │ Hook 系统 │ │ Git 上下文│ │ 对话循环          │  │
│  │ mcp_stdio│ │ hooks    │ │git_context│ │ conversation      │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │ 策略引擎  │ │ Worker   │ │ Lane 事件 │ │ 恢复配方          │  │
│  │policy_eng│ │worker_boot│ │lane_event│ │ recovery_recipes  │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────────┘  │
├─────────────────────────────────────────────────────────────────┤
│                        工具层 (tools)                            │
│  GlobalToolRegistry: 40+ 内置工具 + 插件工具 + MCP 工具          │
│  bash, read_file, write_file, edit_file, glob, grep, WebFetch   │
│  WebSearch, Agent, TodoWrite, Skill, NotebookEdit, PowerShell   │
├─────────────────────────────────────────────────────────────────┤
│                        API 层 (api)                              │
│  ProviderClient ──► AnthropicClient / OpenAiCompatClient        │
│  SSE 流解析 ← HTTP 响应流 ← reqwest (rustls-tls)                │
│  认证: API Key / OAuth PKCE / Bearer Token                      │
├─────────────────────────────────────────────────────────────────┤
│                       插件层 (plugins)                           │
│  PluginManager: 发现 → 安装 → 启用 → Hook 注册 → 工具注册       │
│  来源: builtin / bundled / external                              │
├─────────────────────────────────────────────────────────────────┤
│                      遥测层 (telemetry)                          │
│  SessionTracer: 事件序列号 → TelemetrySink (内存 / JSONL 文件)   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 三、Workspace 结构（9 个 Crate）

| Crate | 代码量 | 职责 |
|-------|--------|------|
| `rusty-claude-cli` | ~12K 行 | CLI 入口，REPL 循环，终端渲染，参数解析 |
| `api` | ~3K 行 | LLM Provider 客户端，SSE 流解析，请求/响应类型 |
| `runtime` | ~40K 行 | 核心运行时：会话、配置、权限、MCP、Prompt、对话循环 |
| `tools` | ~8K 行 | 40+ 工具定义与执行，工具注册表 |
| `commands` | ~2K 行 | 30+ 斜杠命令定义、解析、帮助文本 |
| `plugins` | ~3K 行 | 插件生命周期管理，Hook 集成 |
| `telemetry` | ~1K 行 | 会话追踪，使用量遥测 |
| `mock-anthropic-service` | ~2K 行 | 确定性 Mock 服务，用于 CLI 对比测试 |
| `compat-harness` | ~1K 行 | 从上游 TS 源码提取工具/Prompt 清单，用于对齐检查 |

**依赖关系**（从底到顶）：

```
telemetry ← plugins ← commands ← tools ← runtime ← api ← rusty-claude-cli
```

---

## 四、核心流程详解

### 4.1 启动流程

```
main() → run()
  ├── parse_args()          // 手写参数解析，无 clap
  │   └── CliAction 枚举分发
  ├── LiveCli::init()       // 初始化运行时
  │   ├── ConfigLoader::load()      // 加载配置（User → Project → Local）
  │   ├── PermissionPolicy::new()   // 构建权限策略
  │   ├── McpServerManager::new()   // 启动 MCP 服务器
  │   ├── PluginManager::init()     // 初始化插件
  │   └── Session::load_or_create() // 加载或创建会话
  └── match CliAction
      ├── Repl → repl_loop()
      ├── Prompt → one_shot()
      ├── Doctor → run_diagnostics()
      └── ...
```

### 4.2 REPL 对话循环

```
┌──────────────────────────────────────────────────────┐
│  用户输入                                            │
│    ↓                                                 │
│  InputReader (rustyline + Tab 补全)                  │
│    ↓                                                 │
│  ┌─ 是斜杠命令？                                     │
│  │   是 → SlashCommandSpec 分发 → 执行 → 返回结果   │
│  │   否 ↓                                            │
│  └──────────────────────────────────────────────────┘│
│    ↓                                                 │
│  SystemPromptBuilder 组装 System Prompt              │
│    ├── 项目上下文 (git status, CLAUDE.md, 文件结构)  │
│    ├── 工具定义 (内置 + 插件 + MCP)                  │
│    └── 会话历史 (Session.messages)                    │
│    ↓                                                 │
│  ProviderClient.send_message_streamed()              │
│    ├── 构建 MessageRequest                           │
│    ├── HTTP POST (SSE)                               │
│    └── 流式返回 StreamEvent                          │
│    ↓                                                 │
│  TerminalRenderer 渲染响应                           │
│    ├── 文本: Markdown → syntect 高亮                 │
│    ├── 工具调用: 显示工具名 + 参数                    │
│    └── Thinking: 折叠显示                            │
│    ↓                                                 │
│  ┌─ 响应包含工具调用？                                │
│  │   是 → 执行工具 → 将结果追加到会话 → 再次请求 LLM │
│  │   否 ↓                                            │
│  └──────────────────────────────────────────────────┘│
│    ↓                                                 │
│  保存会话 (JSONL) → 等待下一轮输入                    │
└──────────────────────────────────────────────────────┘
```

### 4.3 工具执行流程

```
LLM 返回 ToolUse content block
  ↓
PermissionEnforcer.check(tool_name, permission_mode)
  ├── ReadOnly → 允许只读工具
  ├── WorkspaceWrite → 允许读写工具
  ├── DangerFullAccess → 允许所有工具
  └── Prompt → 交互式询问用户
  ↓
HookRunner.run_hooks(PreToolUse, tool_name, input)
  ↓ (未被 Hook 中止)
GlobalToolRegistry.execute_tool(tool_name, input)
  ├── 内置工具: 直接分派 (bash, read_file, edit_file, ...)
  ├── 插件工具: 执行 plugin.json 中定义的命令
  └── MCP 工具: 通过 JSON-RPC 调用 MCP 服务器
  ↓
HookRunner.run_hooks(PostToolUse, tool_name, output)
  ↓
返回 ToolResult content block → 追加到会话 → 继续对话循环
```

### 4.4 会话持久化

```
Session 结构:
├── session_id: UUID
├── messages: Vec<ConversationMessage>
│   └── ConversationMessage { role, blocks: Vec<ContentBlock>, usage }
│       ├── ContentBlock::Text(String)
│       ├── ContentBlock::ToolUse { id, name, input }
│       └── ContentBlock::ToolResult { tool_use_id, tool_name, output, is_error }
├── model: String
├── workspace_root: PathBuf
└── compaction: Option<CompactionState>

持久化:
├── 格式: JSONL（每行一条 JSON）
├── 路径: .claw/sessions/<session_id>.jsonl
├── 轮转: 单文件 > 256KB 时轮转，最多保留 3 个轮转文件
└── 压缩: should_compact() 检测后执行 compact_session()
```

---

## 五、关键设计模式

### 5.1 泛型运行时核心

```rust
// conversation.rs 中的核心类型
struct ConversationRuntime<C: ApiClient, T: ToolExecutor> { ... }

trait ApiClient {
    async fn send_message_streamed(&self, request: MessageRequest)
        -> Pin<Box<dyn Stream<Item = StreamEvent>>>;
}

trait ToolExecutor {
    async fn execute(&self, name: &str, input: serde_json::Value)
        -> Result<ToolResult>;
}
```

CLI 层注入具体的 `AnthropicClient` / `OpenAiCompatClient` 和 `GlobalToolRegistry`，测试层可注入 Mock 实现。**这是最核心的架构决策**——将 LLM 调用和工具执行抽象为 trait，实现解耦。

### 5.2 Provider 路由策略

```
模型名 → detect_provider_kind()
  ├── claude-* → Anthropic
  ├── grok-*   → xAI
  ├── openai/* → OpenAI
  ├── qwen/*   → DashScope
  └── 其他     → 检查 OPENAI_BASE_URL 环境变量

别名解析: resolve_model_alias()
  ├── .claw.json 中定义 (如 "quick" → "haiku")
  ├── settings.json 中定义
  └── 内置映射 (如 "opus" → "claude-opus-4-6")
```

### 5.3 分层配置

```
优先级（从低到高）:
  User 级 (~/.claw/settings.json)
    ↓ 被覆盖
  Project 级 (.claw/settings.json)
    ↓ 被覆盖
  Local 级 (.claw/settings.local.json)
    ↓ 被覆盖
  CLI 参数 (--model, --permission-mode, ...)
```

### 5.4 权限模型

```
PermissionMode 枚举:
├── ReadOnly           → 只允许读操作 (read_file, glob, grep)
├── WorkspaceWrite     → 允许读写工作区文件
├── DangerFullAccess   → 允许所有操作 (bash, write_file)
├── Prompt             → 每次操作询问用户
└── Allow              → 静默允许（仅用于内部工具）

PermissionPolicy:
  内置默认规则 + settings.json 中的 allow/deny/ask 规则
  支持按工具名和路径模式匹配
```

### 5.5 工具注册表组合

```
GlobalToolRegistry 构建:
  内置工具 (mvp_tool_specs())     ← tools crate 定义
    +
  插件工具 (plugin.tool_definitions) ← plugins crate 提供
    +
  MCP 工具 (McpServerManager)     ← runtime crate 管理
    ↓
  名称冲突检测 → 拒绝注册
```

---

## 六、MCP (Model Context Protocol) 子系统

MCP 是连接外部工具服务的标准协议。Claw Code 实现了完整的 MCP 客户端：

```
┌─────────────┐    JSON-RPC over stdio    ┌─────────────────┐
│  claw (客户端)│ ◄──────────────────────► │  MCP Server     │
│             │    请求: tools/list         │  (外部进程)     │
│             │    请求: tools/call         │                 │
└─────────────┘                            └─────────────────┘

支持的传输:
├── stdio    → 标准输入/输出（最常用）
├── SSE      → HTTP Server-Sent Events
├── HTTP     → HTTP 请求/响应
├── WebSocket→ 全双工通信
├── SDK      → 内嵌 SDK 模式
└── Managed Proxy → 代理模式

生命周期:
  McpServerManager::new() → 启动子进程
    → tools/list 发现工具 → 注册到 GlobalToolRegistry
    → 用户调用时 → tools/call 执行 → 返回结果
    → 会话结束 → shutdown 子进程
```

---

## 七、40+ 内置工具一览

### 文件操作
| 工具 | 权限 | 功能 |
|------|------|------|
| `read_file` | ReadOnly | 读取工作区文件 |
| `write_file` | WorkspaceWrite | 写入文件（覆盖） |
| `edit_file` | WorkspaceWrite | 精确字符串替换编辑 |
| `glob_search` | ReadOnly | 按 glob 模式查找文件 |
| `grep_search` | ReadOnly | 正则搜索文件内容 |
| `NotebookEdit` | WorkspaceWrite | 编辑 Jupyter Notebook 单元格 |
| `PDFExtract` | ReadOnly | PDF 文本提取 |

### 执行与搜索
| 工具 | 权限 | 功能 |
|------|------|------|
| `bash` | DangerFullAccess | 执行 Shell 命令 |
| `PowerShell` | DangerFullAccess | 执行 PowerShell 命令 |
| `REPL` | DangerFullAccess | 代码 REPL 执行 |
| `WebFetch` | ReadOnly | 抓取 URL 内容 |
| `WebSearch` | ReadOnly | Web 搜索 |

### 任务管理
| 工具 | 权限 | 功能 |
|------|------|------|
| `TaskCreate/Get/List/Update/Stop/Output` | 混合 | 后台任务管理 |
| `TodoWrite` | WorkspaceWrite | Todo 列表管理 |
| `AskUserQuestion` | ReadOnly | 向用户提问 |

### Agent 协调
| 工具 | 权限 | 功能 |
|------|------|------|
| `Agent` | DangerFullAccess | 启动专用子 Agent |
| `RunTaskPacket` | DangerFullAccess | 结构化任务包执行 |
| `TeamCreate` | DangerFullAccess | 创建子 Agent 团队 |
| `Worker*` (8个) | 混合 | Worker 生命周期管理 |
| `LaneCompletion` | ReadOnly | Lane 完成检测 |

### 系统功能
| 工具 | 权限 | 功能 |
|------|------|------|
| `Skill` | ReadOnly | 加载本地 Skill 定义 |
| `Config` | WorkspaceWrite | 读写设置 |
| `EnterPlanMode / ExitPlanMode` | WorkspaceWrite | 计划模式切换 |
| `ToolSearch` | ReadOnly | 搜索延迟/专用工具 |
| `StructuredOutput` | ReadOnly | 结构化输出 |
| `Sleep` | ReadOnly | 等待指定时长 |
| `SendUserMessage` | ReadOnly | 发送消息给用户 |

---

## 八、30+ 斜杠命令

| 分类 | 命令 | 说明 |
|------|------|------|
| **帮助** | `/help`, `/help <topic>` | 命令帮助 |
| **状态** | `/status` | 显示当前状态 |
| **模型** | `/model <name>` | 切换模型 |
| **权限** | `/permissions` | 查看/修改权限 |
| **会话** | `/compact`, `/clear`, `/resume`, `/export` | 会话管理 |
| **诊断** | `/doctor`, `/sandbox` | 环境检查 |
| **成本** | `/cost` | Token 使用量统计 |
| **配置** | `/config` | 查看配置 |
| **资源** | `/agents`, `/mcp`, `/skills`, `/plugins` | 资源查看 |
| **Git** | `/diff`, `/commit`, `/pr`, `/issue` | Git 操作 |
| **规划** | `/ultraplan` | 超级规划 |
| **内存** | `/memory` | 管理持久化记忆 |
| **子代理** | `/subagent` | 子代理操作 |
| **调试** | `/bughunter` | Bug 追踪 |

---

## 九、配置体系

### 配置文件位置

```
~/.claw/settings.json          ← 用户级（全局）
<project>/.claw/settings.json  ← 项目级
<project>/.claw/settings.local.json  ← 本地覆盖
<project>/.claw.json           ← 项目特定默认值
<project>/.claude.json         ← 兼容 Claude Code 格式
```

### 核心配置项

```jsonc
{
  // 权限
  "permissions": {
    "defaultMode": "danger-full-access",
    "allow": ["Bash(npm run *)"],
    "deny": ["Bash(rm -rf *)"]
  },

  // 模型别名
  "aliases": {
    "quick": "haiku",
    "smart": "opus"
  },

  // MCP 服务器
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["server.js"],
      "env": { "KEY": "value" }
    }
  },

  // 插件
  "plugins": {
    "enabled": ["example-bundled"]
  },

  // Hooks
  "hooks": {
    "PreToolUse": [{ "command": "check.sh" }],
    "PostToolUse": [{ "command": "log.sh" }]
  }
}
```

---

## 十、多 Provider 支持

| Provider | 模型 | 认证方式 | 协议 |
|----------|------|---------|------|
| Anthropic | claude-opus-4-6, sonnet-4-6, haiku-4-5 | API Key / OAuth PKCE | Native Messages API |
| xAI | grok-3, grok-3-mini, grok-2 | API Key | OpenAI 兼容 |
| OpenAI | gpt-4o, gpt-5 | API Key | OpenAI 兼容 |
| DashScope | qwen-* | API Key | DashScope 兼容模式 |
| 本地 | 任意 | 无 | OpenAI 兼容 (OPENAI_BASE_URL) |

**Provider 路由逻辑** (`api/src/providers/mod.rs`)：
1. 模型名前缀匹配（`claude-*` → Anthropic, `grok-*` → xAI）
2. 环境变量嗅探（`ANTHROPIC_API_KEY`, `XAI_API_KEY`, `OPENAI_API_KEY`）
3. 兜底：使用 `OPENAI_BASE_URL` 指向本地模型

---

## 十一、测试体系

### 测试规模
- **Rust 测试**: 1074 个 `#[test]` 注解，分布在 73 个源文件中
- **Python 测试**: 1 个测试文件，20 个测试方法
- **集成测试**: 10 个独立测试文件
- **基准测试**: API 请求序列化性能（Criterion）

### 测试覆盖的关键模块

| 模块 | 测试数 | 覆盖内容 |
|------|--------|---------|
| CLI (main.rs) | 149 | REPL 循环、斜杠命令、流式渲染、参数解析 |
| Bash 验证 | 33 | sed/path/只读/破坏性/语义验证 |
| 文件操作 | 13 | 读写、二进制检测、大小限制、边界检查 |
| 权限 | 32 | 模式执行、工具门控、工作区边界 |
| MCP | 58+ | stdio 传输、JSON-RPC、工具生命周期、状态硬化 |
| API Provider | 93+ | Anthropic/xAI/OpenAI 请求构建、流解析、认证 |
| 工具 | 81 | 40 个工具规格和分派 |
| 会话 | 36+ | 持久化、轮转、压缩 |

### CI 流水线

```
GitHub Actions (rust-ci.yml):
├── doc-source-of-truth  → 检查文档过期品牌
├── cargo fmt --all --check
├── cargo test --workspace
└── cargo clippy --workspace
```

---

## 十二、依赖关系图

```
                        ┌───────────────────┐
                        │ rusty-claude-cli   │
                        │ (CLI 入口)         │
                        └───┬───┬───┬───┬───┘
                            │   │   │   │
                ┌───────────┘   │   │   └───────────┐
                ▼               ▼   ▼               ▼
          ┌─────────┐   ┌─────────┐  ┌─────────┐ ┌────────┐
          │   api   │   │commands │  │ tools   │ │plugins │
          │(LLM调用)│   │(斜杠命令)│  │(40+工具)│ │(插件)  │
          └────┬────┘   └────┬────┘  └────┬────┘ └───┬────┘
               │             │            │          │
               └──────┬──────┘            │          │
                      ▼                   │          │
                ┌───────────┐             │          │
                │  runtime  │ ◄───────────┘          │
                │ (核心运行时)│ ◄──────────────────────┘
                └─────┬─────┘
                      ▼
                ┌───────────┐
                │ telemetry │
                │ (遥测)    │
                └───────────┘
```

**关键外部依赖**:
- `tokio` — 异步运行时
- `reqwest` + `rustls-tls` — HTTP 客户端（纯 Rust TLS）
- `serde` / `serde_json` — 序列化
- `crossterm` — 跨平台终端控制
- `rustyline` — 命令行编辑（Tab 补全）
- `syntect` — 语法高亮
- `pulldown-cmark` — Markdown 渲染
- `regex` / `glob` / `walkdir` — 文件搜索
- `criterion` — 基准测试

---

## 十三、关键技术决策

### 13.1 为什么不用 clap？
手写 `parse_args()` 而非使用 clap/structopt，可能原因：
- 减少编译时间（clap 是重量级依赖）
- 完全控制错误消息格式
- 支持非标准的参数语法（如 `-p` 的多种用法）

### 13.2 为什么用 JSONL 而非 SQLite？
- 无需额外依赖
- 天然支持追加写入（高性能）
- 便于人工检查和调试
- 轮转机制替代了复杂的数据管理

### 13.3 为什么泛型化 ConversationRuntime？
- 测试友好：可注入 Mock ApiClient 和 Mock ToolExecutor
- 未来扩展：支持新的 Provider 只需实现 ApiClient trait
- 清晰的边界：LLM 调用和工具执行与业务逻辑解耦

### 13.4 unsafe_code = "forbid"
整个 Workspace 禁止 unsafe 代码，确保内存安全。这是 Rust 安全性的最高级别保证。

---

## 十四、学习路线建议

### 阶段一：理解整体（1 周）
1. 阅读 `README.md`、`USAGE.md`
2. 编译并运行 `claw`，体验 REPL
3. 阅读 `main.rs` 的 `run()` 函数，理解入口流程
4. 阅读 `CliAction` 枚举，理解所有支持的命令

### 阶段二：深入核心（2-3 周）
1. **API 层**：`api/src/client.rs` → `providers/anthropic.rs` → SSE 流解析
2. **运行时**：`runtime/src/conversation.rs` → 对话循环核心
3. **工具系统**：`tools/src/lib.rs` → 工具定义和注册
4. **权限系统**：`runtime/src/permissions.rs` → 权限策略
5. **会话管理**：`runtime/src/session.rs` → 持久化和恢复

### 阶段三：高级主题（2-4 周）
1. **MCP 协议**：`runtime/src/mcp_stdio.rs` → JSON-RPC 通信
2. **插件系统**：`plugins/src/lib.rs` → 生命周期管理
3. **多 Agent**：`runtime/src/worker_boot.rs` + `lane_events.rs` + `policy_engine.rs`
4. **配置系统**：`runtime/src/config.rs` → 分层合并

### 阶段四：实践
- 尝试添加一个新的内置工具
- 编写一个 MCP Server 并连接
- 实现一个自定义插件
- 为现有模块补充测试

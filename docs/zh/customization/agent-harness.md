# Agent 运行框架

Agent 运行框架（agent harness）是 Kimi Code CLI 将系统提示词、工具调用、上下文管理和审批机制串联起来的核心。该框架把「配置」转换为可执行的 Agent，会话过程中不断追加消息、触发工具调用，并在必要时压缩上下文。此页面从代码层面对核心路径进行审计式梳理，便于你理解系统提示词、工具定义与安全护栏的具体实现。

## 框架总览

Kimi Code CLI 的 Agent 执行链路可以概括为以下步骤：

1. CLI 解析配置、创建会话与运行时 (`src/kimi_cli/app.py`)
2. 解析 Agent 规范、加载系统提示词、初始化工具 (`src/kimi_cli/soul/agent.py`)
3. 进入 `KimiSoul` 主循环，执行每轮对话与工具调用 (`src/kimi_cli/soul/kimisoul.py`)
4. 审批系统拦截高风险操作 (`src/kimi_cli/soul/approval.py`)
5. 上下文超出阈值时触发压缩 (`src/kimi_cli/soul/compaction.py`)

## 系统提示词

系统提示词由 Agent 规范文件引用，并在运行时注入内置变量。默认 Agent 的提示词定义在：

- `src/kimi_cli/agents/default/system.md`
- `src/kimi_cli/agents/okabe/agent.yaml`（继承 default 的提示词）

加载逻辑位于 `src/kimi_cli/soul/agent.py`：

- 通过 `load_agent_spec` 解析 `agent.yaml`
- 使用 `_load_system_prompt` 读取 `system_prompt_path` 文件
- 通过 `string.Template(...).substitute(...)` 注入内置变量与 `system_prompt_args`

### 内置变量注入

内置变量来自 `Runtime` 创建阶段 (`src/kimi_cli/soul/agent.py`)：

- `${KIMI_NOW}`：当前时间（ISO）
- `${KIMI_WORK_DIR}`：工作目录绝对路径
- `${KIMI_WORK_DIR_LS}`：工作目录文件列表
- `${KIMI_AGENTS_MD}`：工作目录内 `AGENTS.md` 内容
- `${KIMI_SKILLS}`：已加载 Skill 列表

提示词模板还会合并 `agent.yaml` 中的 `system_prompt_args`，用于扩展自定义变量。

### 运行时生成的提示词

`KimiSoul` 在每次 LLM step 时都会使用 `agent.system_prompt`（已注入变量后的完整字符串）作为 system prompt，调用路径在 `KimiSoul._step`：

- `kosong.step(chat_provider, system_prompt, toolset, history, ...)`

此外，`/init` 与 `/compact` 等内置命令会使用独立提示词：

- `/init`：`src/kimi_cli/prompts/init.md`
- 上下文压缩：`src/kimi_cli/prompts/compact.md`

## Agent 规范与加载

Agent 文件以 YAML 形式描述，入口在 `src/kimi_cli/agentspec.py`：

- `agent.yaml` 定义 `system_prompt_path`、`tools`、`exclude_tools`、`subagents`
- `extend` 支持继承内置 Agent 或相对路径
- `system_prompt_args` 合并而不是覆盖
- 子 Agent (`subagents`) 在加载时解析为绝对路径

加载流程（`load_agent`）：

1. 解析 `agent.yaml`
2. 读取系统提示词并完成变量替换
3. 预先加载子 Agent（让 `Task` 工具可用）
4. 初始化 `KimiToolset` 并加载工具列表
5. 如存在 MCP 配置，加载 MCP 工具

## 工具定义与注册

### 内置工具

内置工具位于 `src/kimi_cli/tools/`，由 `KimiToolset.load_tools` 读取路径并通过反射加载：

- 入口：`src/kimi_cli/soul/toolset.py`
- 工具路径格式：`module:ClassName`（例如 `kimi_cli.tools.shell:Shell`）
- 依赖注入：根据工具构造函数的参数类型自动注入 `Runtime`、`Approval` 等对象

工具描述多来自同目录下的 Markdown 文件（如 `read.md`、`write.md`），通过 `load_desc` 或 `load_desc_jinja` 加载后传入 `CallableTool` 基类。

### MCP 工具

MCP 工具在 `KimiToolset.load_mcp_tools` 中注册：

- 根据 `MCPConfig` 创建 `fastmcp.Client`
- 调用 `list_tools` 获取远端工具定义
- 每个工具包裹为 `MCPTool` 并注册到 toolset
- MCP 工具描述统一带有 `MCP server` 前缀

MCP 工具调用在 `MCPTool.__call__` 中执行，并遵循相同审批流程。

### Wire 外部工具

Wire 模式允许客户端注册外部工具：

- `register_external_tool` 在 `KimiToolset` 中注册 `WireExternalTool`
- 调用时通过 Wire 请求转发给客户端 (`ToolCallRequest`)

该机制只在 Wire 可用时生效，未连接 Wire 会返回错误。

## 运行时与主循环

`KimiSoul` 是核心执行循环 (`src/kimi_cli/soul/kimisoul.py`)：

1. 收到用户输入后创建 `Message`
2. 检查 slash command、Ralph Loop 或普通轮次
3. 进入 `_agent_loop`，重复执行 step 直到完成

### Step 执行流程

每个 step 的关键路径：

1. 检查上下文 token 预算（`loop_control.reserved_context_size`）
2. 必要时触发 `compact_context`
3. 调用 `kosong.step` 执行 LLM 推理并生成工具调用
4. 等待工具结果，写入上下文
5. 若有工具被拒绝，提前结束当前轮次

### 上下文记录与检查点

上下文存储在 `Context` (`src/kimi_cli/soul/context.py`)：

- `append_message` 追加消息并写入 `.jsonl` 记录
- `checkpoint` 写入 `_checkpoint` 记录，供 D-Mail 回滚使用
- `revert_to` 回滚至指定检查点并旋转历史文件

## 审批与安全护栏

Kimi Code CLI 使用审批机制作为主要安全护栏：

### 审批流程

1. 工具调用执行前调用 `Approval.request`
2. 默认模式下触发审批请求，通过 Wire/UI 弹窗确认
3. 支持 YOLO 模式（`--yolo` 或 `/yolo`）自动批准

审批实现位置：

- `src/kimi_cli/soul/approval.py`：审批请求队列、状态管理
- `src/kimi_cli/soul/kimisoul.py`：将审批请求发送到 Wire/UI
- `src/kimi_cli/ui/shell/visualize.py`：Shell 模式审批 UI

### 审批覆盖范围

已内置的工具会在以下操作前请求审批：

- `Shell`：执行终端命令
- `WriteFile` / `StrReplaceFile`：写入或编辑文件
- `MCPTool`：调用 MCP 服务器工具

审批请求要求在工具调用上下文内触发（`Approval.request` 会校验 `current_tool_call`）。

### 工具输入安全性

部分工具包含路径限制与输出截断：

- `ReadFile`：工作目录外读取必须使用绝对路径；限制最大行数/字节数
- `WriteFile` / `StrReplaceFile`：工作目录外写入必须使用绝对路径
- `Glob` / `Grep`：过滤不安全路径与模式
- `ToolResultBuilder`：统一输出截断，防止超长响应

这些限制位于 `src/kimi_cli/tools/file/*` 和 `src/kimi_cli/tools/utils.py`。

## 上下文压缩

上下文压缩由 `SimpleCompaction` 实现：

- 文件：`src/kimi_cli/soul/compaction.py`
- 触发时机：`context_tokens + reserved_context_size >= max_context_size`
- 执行流程：
  1. 保留最近 `max_preserved_messages` 条 user/assistant 消息
  2. 构造压缩输入，附带 `prompts/compact.md`
  3. 调用 LLM 生成压缩结果
  4. 清空上下文并写入压缩后的消息

压缩过程中会丢弃 `ThinkPart`（思考内容），仅保留可见部分。

## 子 Agent 与 Task 工具

子 Agent 由 `LaborMarket` 管理，来源包括：

- Agent 文件内的固定子 Agent (`subagents`)
- `CreateSubagent` 动态创建的子 Agent（默认未启用）

`Task` 工具运行子 Agent 的流程：

1. 为子 Agent 创建独立的 `Context` 文件
2. 启动一个新的 `KimiSoul` 实例
3. 通过 Wire 将子 Agent 输出转发回主会话
4. 返回子 Agent 的最终回应作为工具输出

子 Agent 的提示词通过 `system_prompt_args` 注入 `ROLE_ADDITIONAL`，并在默认子 Agent (`src/kimi_cli/agents/default/sub.yaml`) 中强调「完整总结」要求。

## 关键文件索引

| 领域 | 入口文件 |
| --- | --- |
| Agent 规范 | `src/kimi_cli/agentspec.py` |
| 系统提示词 | `src/kimi_cli/agents/default/system.md` |
| 运行时初始化 | `src/kimi_cli/soul/agent.py` |
| 主循环 | `src/kimi_cli/soul/kimisoul.py` |
| 工具注册 | `src/kimi_cli/soul/toolset.py` |
| 审批机制 | `src/kimi_cli/soul/approval.py` |
| 上下文压缩 | `src/kimi_cli/soul/compaction.py` |
| Slash 命令 | `src/kimi_cli/soul/slash.py` |
| 子 Agent | `src/kimi_cli/tools/multiagent/task.py` |
| 工具实现 | `src/kimi_cli/tools/` |

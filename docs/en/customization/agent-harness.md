# Agent harness

The agent harness ties together system prompts, tool calls, context management, and approvals. It transforms configuration into a runnable agent that iterates through messages, triggers tool calls, and compacts context when needed. This page audits the core paths so you can trace system prompts, tool definitions, and guardrails back to their code origins.

## Harness overview

Kimi Code CLI follows this execution chain:

1. The CLI parses config, creates a session, and builds runtime (`src/kimi_cli/app.py`)
2. Agent specs are loaded, system prompts are rendered, and tools are initialized (`src/kimi_cli/soul/agent.py`)
3. `KimiSoul` runs each turn and tool call (`src/kimi_cli/soul/kimisoul.py`)
4. The approval system gates sensitive actions (`src/kimi_cli/soul/approval.py`)
5. Context compaction runs when the budget is exceeded (`src/kimi_cli/soul/compaction.py`)

## System prompts

System prompts are referenced by agent specs and rendered at runtime with injected variables. The default prompt lives at:

- `src/kimi_cli/agents/default/system.md`
- `src/kimi_cli/agents/okabe/agent.yaml` (inherits default)

Prompt loading happens in `src/kimi_cli/soul/agent.py`:

- `load_agent_spec` reads `agent.yaml`
- `_load_system_prompt` reads `system_prompt_path`
- `string.Template(...).substitute(...)` injects builtin variables and `system_prompt_args`

### Built-in prompt variables

`Runtime` builds the built-in variables (`src/kimi_cli/soul/agent.py`):

- `${KIMI_NOW}`: current time (ISO)
- `${KIMI_WORK_DIR}`: absolute working directory
- `${KIMI_WORK_DIR_LS}`: working directory listing
- `${KIMI_AGENTS_MD}`: contents of `AGENTS.md` if present
- `${KIMI_SKILLS}`: formatted skill inventory

`system_prompt_args` from the agent spec are merged in after these values.

### Other prompt sources

Some system instructions are defined outside the main prompt:

- `/init`: `src/kimi_cli/prompts/init.md`
- Context compaction: `src/kimi_cli/prompts/compact.md`

`KimiSoul` always uses the rendered `agent.system_prompt` for each LLM step.

## Agent specs and loading

Agent specs are YAML files loaded by `src/kimi_cli/agentspec.py`:

- Fields include `system_prompt_path`, `tools`, `exclude_tools`, `subagents`
- `extend` supports inheritance from `default` or a relative path
- `system_prompt_args` merge with inherited values
- Subagent paths are resolved to absolute locations

`load_agent` performs:

1. Parse the agent spec
2. Render the system prompt
3. Load fixed subagents before tools
4. Initialize `KimiToolset` and load tool classes
5. Load MCP tools when configured

## Tool definitions and registration

### Built-in tools

Built-in tools live under `src/kimi_cli/tools/` and are loaded by `KimiToolset.load_tools`:

- Tool path format: `module:ClassName` (e.g. `kimi_cli.tools.shell:Shell`)
- Constructor dependencies are injected based on type annotations (`Runtime`, `Approval`, etc.)
- Tool descriptions are loaded from Markdown files (`read.md`, `write.md`) via `load_desc`

### MCP tools

MCP tools are loaded in `KimiToolset.load_mcp_tools`:

- `fastmcp.Client` connects to each configured server
- `list_tools()` returns tool definitions
- Each tool is wrapped by `MCPTool` and registered in the toolset
- `MCPTool.__call__` runs tool calls and respects approval checks

### Wire external tools

Wire mode allows client-defined tools:

- `register_external_tool` registers a `WireExternalTool`
- Tool calls are forwarded as `ToolCallRequest` messages over Wire
- If Wire is not connected, the tool returns an error

## Runtime and main loop

`KimiSoul` (`src/kimi_cli/soul/kimisoul.py`) orchestrates each turn:

1. The user message is added to context
2. Slash commands or Ralph Loop may intercept execution
3. The main agent loop runs, executing steps until completion

### Step flow

Each step performs:

1. Context budget check (`reserved_context_size`)
2. `compact_context` if needed
3. `kosong.step` to run the LLM with the system prompt and toolset
4. Tool results are awaited and written into context
5. Tool rejection ends the turn early

### Context storage and checkpoints

`Context` (`src/kimi_cli/soul/context.py`) tracks messages and checkpoints:

- Messages are appended to a JSONL file on disk
- `_checkpoint` records support D-Mail rollback
- `revert_to` rotates the file and rebuilds the history

## Approvals and guardrails

The approval system is the primary guardrail for sensitive actions.

### Approval flow

1. Tools call `Approval.request`
2. Requests are sent to Wire/UI for confirmation
3. YOLO mode (`--yolo`, `/yolo`) auto-approves actions

Core locations:

- `src/kimi_cli/soul/approval.py`: approval queue/state
- `src/kimi_cli/soul/kimisoul.py`: routes approvals to Wire
- `src/kimi_cli/ui/shell/visualize.py`: shell approval UI

### Approval coverage

Built-in tools that request approvals include:

- `Shell`: command execution
- `WriteFile` / `StrReplaceFile`: file edits
- `MCPTool`: MCP tool calls

`Approval.request` enforces that approvals happen within a tool call context.

### Input safety constraints

Tool-level checks limit unsafe operations:

- `ReadFile`: absolute paths required outside the working directory; size limits
- `WriteFile` / `StrReplaceFile`: absolute paths required outside the working directory
- `Glob` / `Grep`: safe pattern and directory validation
- `ToolResultBuilder`: output truncation for large responses

See `src/kimi_cli/tools/file/*` and `src/kimi_cli/tools/utils.py`.

## Context compaction

`SimpleCompaction` implements compaction (`src/kimi_cli/soul/compaction.py`):

- Triggered when `context_tokens + reserved_context_size >= max_context_size`
- Preserves the last `max_preserved_messages` user/assistant messages
- Builds compaction input with `prompts/compact.md`
- Drops `ThinkPart` content when writing the compacted message

## Subagents and Task tool

`LaborMarket` holds subagents from agent specs and dynamic creation.

`Task` executes a subagent by:

1. Creating an isolated context file
2. Spawning a new `KimiSoul` for the subagent
3. Forwarding its Wire events back to the main session
4. Returning the subagent’s final response as tool output

The default subagent spec in `src/kimi_cli/agents/default/sub.yaml` injects extra instructions via `ROLE_ADDITIONAL` to ensure a full summary.

## Key file index

| Area | Entry point |
| --- | --- |
| Agent specs | `src/kimi_cli/agentspec.py` |
| System prompt | `src/kimi_cli/agents/default/system.md` |
| Runtime setup | `src/kimi_cli/soul/agent.py` |
| Main loop | `src/kimi_cli/soul/kimisoul.py` |
| Toolset | `src/kimi_cli/soul/toolset.py` |
| Approvals | `src/kimi_cli/soul/approval.py` |
| Compaction | `src/kimi_cli/soul/compaction.py` |
| Slash commands | `src/kimi_cli/soul/slash.py` |
| Subagents | `src/kimi_cli/tools/multiagent/task.py` |
| Tool implementations | `src/kimi_cli/tools/` |

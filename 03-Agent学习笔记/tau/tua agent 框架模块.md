
### **1. 事件驱动架构（Event-Driven Architecture）**

现代 Agent 框架普遍把「核心执行逻辑」和「UI 渲染 / 日志 / 持久化」彻底解耦，核心循环只负责 **emit 事件流**，外部按需订阅。

- **实现方式**：`run_agent_loop` 是一个纯粹的异步生成器（`AsyncIterator[AgentEvent]`），本身不打印任何东西，也不操作文件或 UI。
- **事件层级**（定义在 events.py）：
    - **Agent 级**：`AgentStartEvent` → `AgentEndEvent(messages=new_messages)`
    - **Turn 级**：`TurnStartEvent` → `TurnEndEvent(message, tool_results)`
    - **Message 级**：`MessageStartEvent` → `MessageUpdateEvent`（流式增量）→ `MessageEndEvent`
    - **Tool 级**：`ToolExecutionStartEvent` → `ToolExecutionUpdateEvent` → `ToolExecutionEndEvent`

### **2. 生命周期管理（Lifecycle & Control Flow）**

控制 Agent 何时开始、如何推进多轮对话、何时安全终止或被打断：

- **轮次上限（Max Turns）**：通过 `max_turns` 防止模型陷入死循环（loop.py#L86-L95、L119-L128）。
- **协作式取消（Cancellation）**：通过 `signal: CancellationToken` 在发起模型请求前（L130）和工具执行前（L377）检查是否被用户中止，并记录 `stop_note` 以便生成优雅的 `aborted` 消息。
- **轮次终结决策（Turn Decision）**：`finish_turn` 回调（定义在 turns.py）可以返回 `AgentTurnDecision(action="end" | "continue")`，允许宿主环境在每轮结束时强制终止或强制继续下一轮。

### **3. Hooks 与中间件拦截（Hooks / Interception）**

在不侵入主循环代码的前提下，给扩展（Extensions）、安全审计、状态注入留出挂载点：

- **工具前置拦截 `before_tool_call`**（L371-L376）：返回 `(blocked, block_reason)`。常用于危险命令审批、权限校验；被拦截时会生成 `is_error=True` 的错误结果反馈给模型。
- **工具后置拦截 `after_tool_call`**（L395-L396）：可以改写工具的 `AgentToolResult` 和 `is_error` 状态（例如输出截断、脱敏、或附加系统提示）。
- **轮次结束 Hook `finish_turn`**（L209-L215）：接收 `AgentTurnContext`（包含本轮消息和全量快照），常用于持久化落盘、统计 token 或决定是否提前结束。
- **动态消息注入 Hooks**：`get_steering_messages`（运行中插队纠偏）和 `get_follow_up_messages`（任务结束后追加后续指令）。

### **4. 上下文管理（Context Management）**

Agent 内部保存的「完整历史」与发给模型 API 的「请求上下文」往往不能直接画等号：

- **双轨消息追踪**：
    - `messages`：完整、持久化的对话历史（原地 `append`）。
    - `new_messages`：仅记录**本次 `run_agent_loop` 运行期间新产生**的消息，最终随 `AgentEndEvent` 返回。
- **上下文清洗 `_provider_context(messages)`**（L258-L274）：
    - 过滤掉 `stop_reason in {"error", "aborted"}` 且 `content` 为空的失败消息——本地历史保留它们用于诊断，但不能发给模型，否则会污染下次请求。
    - 调用 `repair_tool_history(...)` 修复不完整的 `ToolCall` / `ToolResultMessage` 配对，保证传给模型 API 的上下文结构合法。

### **5. 模型 API 统一封装（Unified Model Provider Abstraction）**

屏蔽 OpenAI / Anthropic / Google / 本地模型等底层 SDK 差异：

- **协议接口**：`loop.py` 只依赖 provider.py 中定义的 `ModelProvider` 协议：`provider.stream_response(...) -> AsyncIterator[AssistantMessageEvent]`。
- **事件适配器 `_assistant_events`**（L277-L340）：
    - 将底层统一的 Provider 事件（`AssistantStartEvent`、`TextDeltaEvent`、`ThinkingDeltaEvent`、`ToolCall*Event`、`AssistantDoneEvent`、`AssistantErrorEvent`）翻译为 Agent 层的 `MessageStartEvent` / `MessageUpdateEvent` / `MessageEndEvent`。
    - 顺带完成**可观测性计时**（`_response_timing`）：精确统计首字延迟 `time_to_first_output_ms` 和总耗时 `total_duration_ms`。

### **6. 工具执行与异常隔离（Tool Execution & Isolation Boundary）**

- **`_execute_tool_call` 与 `_run_tool`**（L356-L437）：
    - **隔离边界**：工具内部抛出的普通 `Exception` 会被捕获并转化为 `is_error=True` 的 `ToolResultMessage`（L433-L434），让模型有机会看到报错并自我纠正，而不是把整个 Agent 进程炸掉；同时放行 `asyncio.CancelledError`。
    - **流式进度回调**：通过 `on_update` 收集工具执行中的中间输出，并在工具结束后转化为 `ToolExecutionUpdateEvent`（L387-L393）。
    - **批量终止提示（`terminate`）**：如果工具结果标记 `result.terminate is True`，且本批所有工具都如此，则 `has_more_tools` 变为 `False`，避免模型再多跑一轮无效总结（L187、L206-L208）。
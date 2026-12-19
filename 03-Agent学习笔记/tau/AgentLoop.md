## 一、 完整过程

0. 入参
```python
async def run_agent_loop(
    *,
    # 模型信息
    provider: ModelProvider,
    model: str,
    # 上下文信息
    system: str,
    messages: list[AgentMessage],
    tools: list[AgentTool],
    prompts: Sequence[AgentMessage] = (),
    # 补丁消息
    prelude_messages: Sequence[AgentMessage] = (),
    # 中断信号
    max_turns: int | None = None,
    signal: CancellationToken | None = None,
    # session_id
    session_id: str | None = None,
    # hooks
    get_steering_messages: Callable[[], Sequence[AgentMessage]] | None = None,
    get_follow_up_messages: Callable[[], Sequence[AgentMessage]] | None = None,
    before_tool_call: BeforeToolCall | None = None,
    after_tool_call: AfterToolCall | None = None,
    finish_turn: FinishTurn | None = None,
) -> AsyncIterator[AgentEvent]:
```

1. 初始化工作：
	- 将 `prompts` 添加到 `messages`（全局历史持久存储） 和 `new_messages`（本次对话消息）
	- 广播 `AgentStartEvent` 和`TurnStartEvent`
	- 播报补丁消息 `prelude_messages` 和用户输入 `prompts`（都作为MessageEvent事件）
2. 拉取Hooks：外循环前，拉取用户强行插进来的新消息，存入 `pending`
3. 进入外循环
4. 进入内循环：判断 `while has_more_tools or pending`
5. 如果不是第一轮 Turn，播报事件 `TurnStartEvent`
6. 播报并消费 pending steering 消息
	- 将 pending中的 message 添加到 `messages` 和 `new_messages`
	- 作为MessageEvent事件播报
7. 检查 `if turn > max_turns` 和 `signal.is_cancelled()`，执行终止流程
	-  将错误消息添加到 `messages` 和 `new_messages`
	- 作为MessageEvent事件播报
	- 执行 `_finish_turn` hooks
	- 播报`TurnEndEvent` 和 `AgentEndEvent`
	- return 返回，退出 agent loop
8. 工具执行：对每一个工具调用，执行 `_execute_tool_call`，判断处理收到的事件
	- 工具执行结束事件`ToolExecutionEndEvent`，事件中包含了工具的调用结果`result`和执行完毕标志`terminate`，统计到 `all_tools_terminate`
	- 从`MessageEndEvent`获取工具结果`result`，并添加到 `tool_results`、`messages` 和 `new_messages` 中
	- 从工具的读取结果中，查看是否中断/出错，`stop_note`记录出错信息
	- 原样广播工具内部的事件 `yield event`
9. 检查是否有更多的工具调用 `has_more_tools`，主要通过`all_tools_terminate`
10. 执行 `_finish_turn` hooks，返回`decision`,广播`TurnEndEvent`,如果`decision`决定结束，则广播`AgentEndEvent`，然后return返回，退出 agent loop
11. turn += 1，拉取Hooks：每一个Turn 循环结束前，拉取用户强行插进来的新消息，存入 `pending`，进入下一轮 Turn
12. 没有工具调用，所有 Turn 结束，退出内循环
13. 执行追加消息 hooks，执行`get_follow_up_messages`，返回`follow_ups`，如果有追加消息，将其添加到`pending`，然后继续进入 Turn，没有则直接 break 结束，广播`AgentEndEvent`

## 伪代码
```python
async def agent_loop(llm, tools, system, messages, max_turns=10, hooks=None):
    for turn in range(max_turns):
        # 1. 上下文准备 & 模型推理（统一封装）
        context = prepare_context(messages)          # 裁剪/修复残缺的 tool_call
        assistant_msg = await llm.chat(system, context, tools)
        messages.append(assistant_msg)
        emit("assistant_message", assistant_msg)     # 事件驱动，解耦 UI

        # 2. 终止条件：模型没有调用工具，说明已经给出最终回答
        if not assistant_msg.tool_calls:
            return assistant_msg

        # 3. 执行工具调用（ReAct 的 Act + Observe）
        for call in assistant_msg.tool_calls:
            # Hook 扩展点：前置拦截（如权限审批）
            if hooks and hooks.before_tool(call) == "block":
                result = ToolResult(call.id, "Blocked by policy", is_error=True)
            else:
                # 异常隔离：工具报错不能崩掉循环，而是把错误喂回给模型自愈
                try:
                    output = await tools[call.name].run(call.args)
                    result = ToolResult(call.id, output, is_error=False)
                except Exception as e:
                    result = ToolResult(call.id, str(e), is_error=True)

            messages.append(result)
            emit("tool_result", result)

    raise RuntimeError("Exceeded max_turns")
```

### **扩展点**

1. **怎么支持流式输出（Streaming）和取消（Cancellation）？**
    - 把 `await llm.chat(...)` 改成 `async for event in llm.stream(...)`，在每次循环和工具执行前检查 `cancel_token.is_cancelled()`。
2. **怎么处理用户中途插话（Steering）或任务结束后的追问（Follow-up）？**
    - 在单层 `for` 循环外再套一层队列检查（即 `tau` 的双层循环）：每轮工具执行完检查 `steering` 队列，循环准备 `return` 前检查 `follow_up` 队列。
3. **上下文爆了或中途出错怎么办？**
    - `prepare_context(messages)` 负责两件事：过滤掉空失败消息、修复配对缺失的 `tool_call / tool_result`（防止下次请求报 API 400 错误），以及触发压缩（Compaction）。
4. **为什么要用 `emit()` 事件机制而不是直接 `print`？**
    - 保证核心 Agent 循环（`tau_agent`）与 CLI、Web、TUI 前端完全解耦，同一套循环可以同时驱动终端打印、JSON RPC 或富交互界面。
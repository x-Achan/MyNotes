
## 1. 唯一的公开函数

设计：流式产出事件
使用异步生成器（async + yield）实现，调用方不会立刻执行，而是拿到一个 `AsyncIterator[AgentEvent]`，调用方用 `async for event in run_agent_loop(...)` 驱动它,每一个yield都在向外部推送事件

```python
async def run_agent_loop(...) -> AsyncIterator[AgentEvent]
```

## 2. AgentLoop的输入

```python
async def run_agent_loop(
    *,
    provider: ModelProvider,          # 模型提供方（能流式返回 assistant 事件）
    model: str,                       # 模型名
    system: str,                      # system prompt
    messages: list[AgentMessage],     # 全量持久对话历史，不等于上下文窗口
    tools: list[AgentTool],           # 可用工具集合
    prompts: Sequence[AgentMessage] = (),          # 本次新增的用户输入
    prelude_messages: Sequence[AgentMessage] = (), # 只在事件里播报、不进 provider 上下文的消息
    max_turns: int | None = None,     # 最大轮数
    signal: CancellationToken | None = None,       # 取消令牌
    session_id: str | None = None,
    get_steering_messages: ... = None,   # 回调：主动拉取用户插入的消息
    get_follow_up_messages: ... = None,  # 回调：主动拉取追加任务
    before_tool_call: ... = None,        # 钩子：工具调用前的决策钩子
    after_tool_call: ... = None,         # 钩子：工具调用后的改写钩子
    finish_turn: FinishTurn | None = None, # 回调：每轮结束时的决策钩子
)
```

>取消令牌：一个令牌对象，多处共享，所有参与方都能看到、且能主动通知“已取消”的对象，所有携程自己检查标志，主动退出（跨组件共享的停止信号）

>回调：把一个函数组为参数传进去，让被调用方在合适的时机反过来调用它（策略注入）

## 3.  终止路径模板

- 构造错误消息
- 双写历史
- 播报消息事件
- 调用钩子（让外部做决策/记录）
- 收尾事件

## 4. 循环前的状态初始化


pending：用户消息插入，在每个 turn 开始/结束（边界）主动向外部拉取
```python
pending = tuple(get_steering_messages() if get_steering_messages else ())
```


## 5. 决策钩子

Callback 回调：A 函数把 B 函数作为参数传进去，B 就是回调
Hook 钩子：是特定时机、特定位置的回调，当代码运行到某个位置时，就会触发钩子上挂载的函数

本轮（Turn）物理执行结束前的 Hook：finish_turn

## 6.大模型流式输出的底层适配层与事件转换器

抹平不同大模型厂商的流式事件差异，将其统一转换为框架标准的事件（`AgentEvent`）抛给上层，同时顺便统计性能耗时
## 事件体系和Agent状态机
##### 事件类型

运行级（整个Agent一次）：AgentStartEvent、AgentEndEvent
轮次级（每个turn）：TurnStartEvent、TurnEndEvent

消息事件：主要用于通知前端，包含三个：
- MessageStartEvent
- MessageUpdateEvent
- MessageEndEvent
使用 Start 和 End 包裹的流式输出
- **过程**：`MessageStartEvent` -> 循环 `yield MessageDeltaEvent`（前端不断追加文字，耗时几秒到几十秒） -> `MessageEndEvent`
- **为什么需要包裹**：因为中间有很长的耗时，前端需要知道什么时候开始，什么时候结束，以便展示 Loading 状态

工具级（每个tool call一次）：ToolExecutionStartEvent、ToolExecutionUpdateEvent、ToolExecutionEndEvent
>工具事件和消息事件是双轨并行的

# 其他

 因为大模型输出的文本是碎片化的（比如 `"你"`, `"好"`, `"世"`, `"界"`）。如果只传碎片（`delta`），前端渲染时得自己做字符串拼接，极其容易出错（尤其是遇到多模态或工具调用时）。带上 `partial`（当前拼接好的完整消息快照），前端直接整个替换渲染即可，**极大地降低了前端状态管理的复杂度**

**Protocol 的“鸭子类型”**：`Protocol` 是 Python 3.8 引入的。它表示：**你不需要显式继承这个类**。只要你的类实现了 `stream_response` 这个同名方法，并且参数和返回值类型对得上，Python 的类型检查器（如 MyPy、Pyright）就会认为你这个类**符合** `ModelProvider`


provider原生事件：provider_events包括打字、思考、工具
```python
type AssistantMessageEvent = Annotated[
    AssistantStartEvent
    | TextStartEvent
    | TextDeltaEvent
    | TextEndEvent
    | ThinkingStartEvent
    | ThinkingDeltaEvent
    | ThinkingEndEvent
    | ToolCallStartEvent
    | ToolCallDeltaEvent
    | ToolCallEndEvent
    | AssistantDoneEvent
    | AssistantErrorEvent,
    Field(discriminator="type"),
]
```
==重点：事件本身就是信息的载体==，其中每一个事件都携带最新模型输出的全量快照 partial 字段
```python
class ToolCallEndEvent(WireModel):
    type: Literal["toolcall_end"] = "toolcall_end"
    content_index: int
    tool_call: ToolCall
    partial: AssistantMessage
```
source：一个产生事件的异步迭代器
```python
source: AsyncIterator[AssistantMessageEvent] = provider.stream_response(
        model=model,
        system=system,
        messages=messages,
        tools=tools,
        signal=signal,
        session_id=session_id,
    )
```

接收底层 Provider 吐出的原始 `AssistantMessageEvent`，转换并包装成上层标准的 `AgentEvent`（也就是 `MessageStart/Update/End`），同时精准计算耗时指标（Timing）

外层Agent状态机来看，只关心Message，不关心是思考（Thinking）”、“打字（Text）”，还是在“拼工具参数（ToolCall）”


底层的细碎事件，都会包装成**Message 的生命周期事件（Start / Update / End）**


# Message管理



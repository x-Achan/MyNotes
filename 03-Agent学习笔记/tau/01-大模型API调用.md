## 一、LLM返回JSON

大模型返回零碎的 JSON 字符串，没有面向对象的 Event 概念，且各家厂商 JSON 格式不同，框架需要对JSON 进行封装，屏蔽各大厂商的差异

模型指挥吐出 JSON 字符串，主要包含：**正式文本Text、思考过程 Thinking、工具调用Tool**类似：
```json
data: {"id":"chatcmpl-123","object":"chat.completion.chunk","choices":[{"delta":{"content":"你"},"index":0}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","choices":[{"delta":{"content":"好"},"index":0}]}

data: {"id":"chatcmpl-123","object":"chat.completion.chunk","choices":[{"delta":{},"finish_reason":"stop","index":0}]}

data: [DONE]
```

## 二、provider事件封装

LLM每次输出，都会产生一个 Delta 事件
Tua将这三种类型，封装为 Provider 内层事件`AssistantMessageEvent`，主要包括：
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
==关键：事件本身就是信息的载体==，每一个事件都携带最新模型输出的**全量快照 partial** 

## 三、转化为Message事件

通过`provider.stream_response`，捕获底层的 provider 事件`AssistantMessageEvent`，保存到source 列表中

```python
source: AsyncIterator[AssistantMessageEvent] = provider.stream_response(...)
```

在`AssistantMessageEvent`中包含了大模型的输出结果，输出都需要添加到上下文，属于Messgae范畴，因此将`AssistantMessageEvent`的Text、Thinking、Tool相关事件，全都翻译为 Agent 层的消息增量事件 `MessageUpdateEvent` 
```python
yield MessageUpdateEvent(                
	message=event.partial,
	assistant_message_event=event,
)
```

`MessageUpdateEvent`包含 `AssistantMessageEvent`字段，实际是**底层的信息**的包裹，保留细粒度语义

>provider 事件中包含 Start/End/Error，同样翻译为 Message 的 Start/End，这里的翻译是指异步迭代器，遍历过程中，当捕获到原事件时，广播为新事件

## 四、问题

#### 1.为什么要做两层事件？不直接JSON->MessageEvent

底层网络解析和上层业务状态分层解耦：
- **内层（`AssistantMessageEvent`）**：只对 Provider 负责。它关心的是“底层协议怎么解析”
- **外层（`MessageUpdateEvent`）**：只对状态机和前端负责。它关心的是“生命周期怎么流转”
模型厂商如果添加新的音频JSON，只需要改内层 Provider，外层Agent状态机不变

完整链路
```
[大模型 API]
    │ 吐出: data: {"choices": [{"delta": {"content": "你"}}]}
    ▼
[Provider 适配层] (解析 JSON + 碎片拼装 + 实例化)
    │ 产出: TextDeltaEvent(delta="你", partial=...)
    ▼
[Agent 状态机映射层] (统一降维 + 生命周期包装)
    │ 产出: MessageUpdateEvent(message=partial)
    ▼
[前端 / 外部业务]
    │ 渲染: 打字机效果、更新 UI、调用 Hooks
```

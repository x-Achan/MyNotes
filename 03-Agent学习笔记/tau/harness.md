


- **记录水位线**：`repaired_from` 记住了当前历史列表的长度（就像给水库刻了一个水位线）。
- **偷偷修补**：`_append_interrupted_tool_results()` 会去检查历史里有没有“发起了工具调用，但没收到结果”的悬空消息（通常是因为上一次运行时断网或用户强退）。如果有，它就伪造一条“工具被中断”的结果塞进列表。
- **切片提取**：`repairs` 取出了刚刚被偷偷塞进去的补丁消息
```python
TextContent(text="Tool call interrupted by user")
```

紧接着，它把这些补丁作为 `prelude_messages=repairs` 传给了底层的 `run_agent_loop`。
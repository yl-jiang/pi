# Pi 源码阅读进度

## 目标

理解 Pi 交互式 TUI 与 Agent 后端的主流程，不按行通读整个仓库。

## 当前状态

- 正在阅读：`packages/agent/src/agent.ts`
- 当前段落：`Agent` 类整体考察，正在考察 `agent_end` 与 idle 的区别
- 下一步：根据回答决定补讲或收尾本次 `Agent` 类考察

## 已读与已讨论

- `packages/agent/src/agent.ts:1-193`：用户已看完 `Agent` 类之前的内容并有大致了解；细节理解程度尚未逐项考察。
- `packages/agent/src/agent.ts:194-263`：考察确认用户理解构造时不执行 `streamFn`，而是在底层 loop 请求模型时使用；经代码流程追问后，用户确认理解 `initialState.systemPrompt` 先被转换成 `_state.messages` 中的 system message，读取 `state.systemPrompt` 时再从中推导。
- `packages/agent/src/agent.ts:71-147`：已讨论内部可变状态、初始数组复制、从消息记录推导 system prompt，以及构造选项的分类。
- `packages/agent/src/agent-loop.ts`：用户已大概读完；了解其负责底层 Agent 执行循环。
- `packages/agent/src/agent.ts:379-390`、`agent.ts:441-455`、`agent.ts:517-566`：考察中用户能独立说出 `prompt()` → `normalizePromptInput()` → `runPromptMessages()` → `runWithLifecycle()` → `runAgentLoop()` 的主链，以及 `activeRun` 在 `runWithLifecycle()` 中赋值；补充了 `finally` 中的 `finishRun()` 负责最终清理。
- `packages/agent/src/agent.ts:575-622`：考察中用户确认 `message_end` 监听器执行时消息已进入 `state.messages`；经代码顺序讲解后，确认理解 `processEvents()` 先更新状态，再按订阅顺序逐个等待监听器。
- `packages/agent/src/agent-loop.ts:292-317`：考察中用户能说出 steering 在当前工具结果完成后作为下一轮 user 输入，且 follow-up 不会同时消费；补充 follow-up 只在 Agent 本来准备停止时轮询后，用户确认继续下一点。
- `packages/agent/src/agent.ts:392-420`：再次考察 `continue()` 后，用户能正确判断 assistant 结尾优先选择 steering、不能直接续跑 assistant 结尾，且另一个队列不会被丢弃。
- `packages/agent/src/agent.ts:354-361`、`agent.ts:517-566`：考察发现用户尚不清楚 `waitForIdle()` 的外部调用时机，以及 `agent_end` 监听器未结束时 Promise 与 `isStreaming` 的状态；已针对该点补讲，待后续确认。
- `packages/agent/src/agent.ts:379-390`：已讨论 TypeScript 函数重载；前两个 `prompt` 是调用签名，第三个是唯一运行时实现。
- `packages/ai/src/utils/transcript.ts:10-23`：已确认 `createInitialSystemMessage` 在无 prompt 但有 tools 时返回 `content: ""` 的 system message；prompt 和 tools 都为空时返回 `undefined`。
- 已确认阅读主线：TUI 输入 → `AgentSession` → `Agent` → `agent-loop` → LLM，随后事件回流并渲染。

## 阅读方式

每次阅读一个小段落，结合调用关系解释；用户提问后继续。只根据用户的提问、反馈和考察结果记录已理解的内容，不根据助手的输出更新进度，不把讲解等同于已经掌握。

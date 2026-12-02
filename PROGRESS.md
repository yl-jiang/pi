# Pi 源码阅读进度

## 目标

理解 Pi 交互式 TUI 与 Agent 后端的主流程，不按行通读整个仓库。

## 当前状态

- 正在阅读：`packages/agent/src/agent-loop.ts` 的取消处理
- 当前知识点：`runLoop()` 如何将传入的 `AbortSignal` 传递给模型请求、工具执行和生命周期钩子，以及 abort 后的两条结束路径
- 理解状态：待复习。用户主动追问 `runLoop` 的 `signal` 处理；已结合源码说明协作式取消、`stopReason: "aborted"` 正常返回与异常上抛两条路径，但此前相关分支理解尚未完全确认。
- 下一步：沿用用户此前停止自动考察的要求，不针对本知识点自动出题；等待用户反馈或明确要求加题。TUI 主链路与仓库分层知识点也仍待考察确认。

## 理解跟踪

- `packages/agent/src/agent.ts:1-193`：用户已看完 `Agent` 类之前的内容并有大致了解；细节理解程度尚未逐项考察。
- `packages/agent/src/agent.ts:194-263`：部分理解。用户明确指出会话中会增删改 system message，说明已抓住 `messages` 作为可变事实来源这一核心；但将“provider 只支持一个 system role”直接作为 `state.systemPrompt` getter 的设计原因，尚需区分 getter 的状态一致性与 `resolveTranscript()` / `collapseSystemMessages()` 的传输适配职责。上一轮开放设计题不符合用户“考察已读代码理解”的目标，已作废且不作为评价依据；后续改用具体函数行为、调用链和状态变化的直接问题。
- `packages/agent/src/agent.ts:71-147`：已讨论内部可变状态、初始数组复制、从消息记录推导 system prompt，以及构造选项的分类。
- `packages/agent/src/agent-loop.ts`：用户已大概读完；了解其负责底层 Agent 执行循环。
- `packages/agent/src/agent.ts:379-390`、`agent.ts:441-455`、`agent.ts:517-566`：考察中用户能独立说出 `prompt()` → `normalizePromptInput()` → `runPromptMessages()` → `runWithLifecycle()` → `runAgentLoop()` 的主链，以及 `activeRun` 在 `runWithLifecycle()` 中赋值；补充了 `finally` 中的 `finishRun()` 负责最终清理。
- `packages/agent/src/agent.ts:575-622`：考察中用户确认 `message_end` 监听器执行时消息已进入 `state.messages`；经代码顺序讲解后，确认理解 `processEvents()` 先更新状态，再按订阅顺序逐个等待监听器。
- `packages/agent/src/agent-loop.ts:292-317`：考察中用户能说出 steering 在当前工具结果完成后作为下一轮 user 输入，且 follow-up 不会同时消费；补充 follow-up 只在 Agent 本来准备停止时轮询后，用户确认继续下一点。
- `packages/agent/src/agent.ts:392-420`：已理解。本轮考察中，用户正确回答 `s1` 作为新运行输入，steering 队列剩 `s2`、follow-up 队列剩 `f1`；并能结合底层 `getSteeringMessages()` 的轮询解释 `skipInitialSteeringPoll: true` 用于避免 `continue()` 已取过 steering 后立即重复获取。
- `packages/agent/src/agent.ts:354-361`、`agent.ts:517-566`：已理解。考察中用户正确判断 `agent_end` 监听器阻塞时 `isStreaming === true`、`activeRun.promise` 为 pending，且 `waitForIdle()` 不能继续；追问后能指出 `agent_end` 发出后仍有 listener 需要执行，因此 `finishRun()` 必须等待。
- `packages/agent/src/agent.ts:379-390`：已讨论 TypeScript 函数重载；前两个 `prompt` 是调用签名，第三个是唯一运行时实现。
- `packages/ai/src/utils/transcript.ts:10-23`：已确认 `createInitialSystemMessage` 在无 prompt 但有 tools 时返回 `content: ""` 的 system message；prompt 和 tools 都为空时返回 `undefined`。
- 已确认阅读主线：TUI 输入 → `AgentSession` → `Agent` → `agent-loop` → LLM，随后事件回流并渲染。

- `packages/agent/src/agent.ts:349-361`、`agent.ts:517-566`、`packages/agent/src/agent-loop.ts:250-264`：部分理解。考察 `abort()` 到 `finishRun()` 的执行过程时，用户指出会经过 `handleRunFailure()`，答到了 `executor` 抛错后的 catch 分支；但漏掉底层 stream 返回 `stopReason: "aborted"` 消息、Agent loop 正常发出结束事件并 return 的分支，该分支不经过 `handleRunFailure()`。两条分支最终都通过 `finally` 执行 `finishRun()`。本轮考察已超过用户指定的 3 道，用户明确要求停止；不再自动追问，未确认分支保留为部分理解。

## 阅读方式

每次阅读一个小段落，结合调用关系充分讲解。进入下一个知识点前只出一道考察题，等待回答后评价理解程度并立即更新“当前状态”和“理解跟踪”，记录具体误区、补讲结果和下一步。文件只保留当前快照；不根据助手输出推进进度，不把讲解等同于已经掌握。

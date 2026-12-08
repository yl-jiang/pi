# Pi 源码阅读进度

## 目标

理解 Pi 交互式 TUI 与 Agent 后端的主流程，不按行通读整个仓库。

## 当前状态

- 正在阅读：`packages/agent/src/agent-loop.ts:518-660` → `packages/ai/src/api/transform-messages.ts:179-255`
- 当前知识点：一个 assistant 含多个 toolCall 时，从中间 toolResult 分支会留下 orphaned toolCall，以及发送模型前的合成错误结果补全
- 理解状态：部分理解。用户提出多工具结果场景，确认此前“仍保持配对”的结论只对单工具或选择最后结果成立；已补讲内部上下文缺口与 provider 转换层的补全行为，理解程度尚待行为问题确认。
- 下一步：等待当前知识点的一道行为考察回答；确认后回到 `sdk.ts:209-294`，继续确认工具修饰符模式为何不上锁。

## 讲解方式纠正（用户明确提出）

- 用户指出此前讲解“太跳跃、不符合人类阅读代码习惯”。已改为：先交代函数职责与输入优先级，再严格按文件行序走，每步说明上一行产出的变量在这一行如何被消费，最后给出数据流总览。后续讲解一律遵循此顺序，禁止先抛概念定义再回头对代码。

## 理解跟踪

- `packages/coding-agent/src/core/messages.ts:19-24`、`messages.ts:157-204`、`agent-loop.ts:390-417`：部分理解。已讲解 `branchSummary` 的来源、消息转换、TUI 操作和选中条目的保留；用户进一步提出一个 assistant 含多个 toolCall 的场景，证明此前“仍保持配对”的概括过宽。已补讲：从中间结果分支会使后续 toolCall 在内部上下文中缺失真实结果，`transformMessages()` 会插入 `No result provided` 的合成错误结果以满足 provider 配对要求；等待行为考察确认。
- `packages/coding-agent/src/core/sdk.ts:209-294`：部分理解。用户已理解修饰符与 `noTools === "all"` 的绑定；尚待确认“修饰符模式且非 all 时 `allowedToolNames === undefined` 表示不上锁”。

- `packages/coding-agent/src/cli.ts:6`、`main.ts:605-1072`、`agent-session-runtime.ts:452-469`、`sdk.ts:191-480`、`interactive-mode.ts:1276-1377`、`agent-session.ts:1958-2211`、`agent.ts:379-455`、`agent-loop.ts:111-329`：待考察。已讲解一次启动组装、每轮 prompt 执行、模型/工具循环和事件订阅回流，并提供 `diagrams/pi-core-call-chain.html` 时序图。
- `packages/coding-agent/src/main.ts:812-847`、`agent-session-services.ts:135-154`、`resource-loader.ts:541-564`：已理解。用户正确回答 `shouldResolveProjectTrust === false` 时传入 `undefined`，`reload()` 不执行信任回调，也不会进入 `project-trust.ts`；未暴露具体误区。
- `packages/coding-agent/src/main.ts:915-926`、`agent-session-services.ts:220-238`、`sdk.ts:191-212`：已理解。用户正确指出 CLI 已创建 `runtimeSettingsManager` 和 `resourceLoader`，因此不会重复创建或重载；补讲明确直接判断依据是对应 `options` 属性已存在，使 `??` 回退和 `if (!resourceLoader)` 分支不执行。
- `packages/coding-agent/src/core/session-manager.ts:390-575`、`session-manager.ts:1515-1521`：待考察。用户追问 `buildSessionContext()`；已按类方法到函数级投影的调用链，讲解当前分支路径、设置提取、压缩裁剪、上下文编辑和消息转换。
- `packages/coding-agent/src/core/sdk.ts:209-251`：待考察。已按代码顺序讲解现有会话识别、显式模型优先、历史模型恢复和初始模型回退；用户先追问 `buildSessionContext()`，模型恢复问题尚未回答。
- `packages/coding-agent/src/core/resource-loader.ts:559-565`、`resource-loader.ts:617-626`：需复习。用户明确跳过该知识点，未进行行为考察，不记为已理解。
- `packages/coding-agent/src/core/project-trust.ts:48-97`：需复习。首次行为考察回答“不知道”，尚未确认扩展决定优先于已保存决定和默认策略，以及 `remember: false` 对持久化的影响；按用户要求暂缓该细节，先理解外层调用链。

- `packages/coding-agent/src/core/trust-manager.ts:186-215`：已理解。用户正确判断 `cwd=/work/app`、父目录存在 `/work/.agents/skills` 时返回 `true`；补讲确认用户级 `~/.agents/skills` 的排除不会抵消项目级命中，未暴露具体误区。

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

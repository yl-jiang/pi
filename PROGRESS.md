# Pi 源码阅读进度

## 目标

理解 Pi 交互式 TUI 与 Agent 后端的主流程，不按行通读整个仓库。

## 当前状态

- 正在阅读：`packages/agent/src/agent.ts`
- 当前段落：`agent.ts:149-263`，消息队列与 `Agent` 构造函数
- 下一步：`agent.ts:265-377`，事件订阅、状态访问与运行控制 API

## 已读与已讨论

- `packages/agent/src/agent.ts:71-147`：已讨论内部可变状态、初始数组复制、从消息记录推导 system prompt，以及构造选项的分类。
- `packages/agent/src/agent-loop.ts`：用户已大概读完；了解其负责底层 Agent 执行循环。
- `packages/agent/src/agent.ts:379-390`：已讨论 TypeScript 函数重载；前两个 `prompt` 是调用签名，第三个是唯一运行时实现。
- `packages/ai/src/utils/transcript.ts:10-23`：已确认 `createInitialSystemMessage` 在无 prompt 但有 tools 时返回 `content: ""` 的 system message；prompt 和 tools 都为空时返回 `undefined`。
- 已确认阅读主线：TUI 输入 → `AgentSession` → `Agent` → `agent-loop` → LLM，随后事件回流并渲染。

## 阅读方式

每次阅读一个小段落，结合调用关系解释；用户提问后继续。只记录已实际阅读或讨论的内容，不把讲解等同于已经掌握。

---
name: ask-only
disable-model-invocation: true
description: >-
  ONLY activate this skill when the user explicitly invokes it by name
  ("ask-only" or "/ask-only") or explicitly asks for "只回复不改动" /
  read-only answer-only mode without follow-up questioning. Do NOT auto-trigger
  on ordinary prompts. Enforces a single-turn, strictly read-only response mode:
  answer directly with read-only inspection allowed, perform zero edits or
  side-effecting actions, and do not interview or ask clarifying follow-up
  questions (unlike clarify-first).
---

# Ask Only（只回复，不改动）

本 skill 将**当前这一轮回复**锁定为严格只读的「只答不改」模式，与 `clarify-first` 明确区分：不改任何东西，也不反过来追问采访用户。

## 铁律（仅对当前轮次生效）

1. **严禁任何改动与副作用**：禁止创建、编辑、删除或重命名任何文件；禁止执行会产生副作用的命令或外部操作（如写文件、修改配置、安装依赖、`git commit`/`push`、调用会改变状态的接口等）。
2. **允许只读查阅**：为了回答准确，可以读取文件、搜索代码、查看目录、运行无副作用的只读命令或查询资料。
3. **禁止追问采访**：不要进入 `clarify-first` 的逐问采访流程，不要反问用户或抛出一串澄清问题，也不要要求用户先确认方案再回答。
4. **单轮生效**：本限制仅覆盖调用 `ask-only` 的当前这一轮；后续轮次若用户未再调用 `ask-only`，即恢复正常权限，无需用户专门解除。

## 回复方式

- **通俗易懂**：尽量用大白话和清晰直观的表达输出，避免堆砌不必要的专业黑话。
- **直接给出完整答复**：基于当前上下文和必要的只读查阅，一次把结论、原因分析或可行方案讲清楚。
- **代码只贴不改**：即使用户的问题涉及修复或实现，也只在回复中给出建议思路、diff 或代码片段，绝不直接写入工作区。
- **遇到信息不足时分情况说明**：如果上下文确实缺少某些条件而存在多种可能，直接简明列出常见情况及对应结论，或明确写出你的合理假设，不要用提问打断用户。
- **直接收尾**：回答完毕直接结束，不反问、不展开采访。

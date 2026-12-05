---
name: user-view
disable-model-invocation: true
description: >-
  ONLY activate this skill when the user explicitly invokes it by name
  ("user-view" or "/user-view") or explicitly asks to inspect an update or plan
  from a real end-user's perspective. Do NOT auto-trigger on ordinary prompts.
  Strictly read-only: translates either completed code changes (git diff /
  recent commits / live preview) or an agreed pre-implementation plan (such as
  right after clarify-first Step 3) into a plain-language user-perspective
  walkthrough, before-vs-after comparison, and UX checkup without editing code
  or jumping ahead to implementation.
---

# User View（站在用户视角看更新）

本 skill 让 AI 摘掉“程序员视角”，完全站在**真实普通用户**的眼睛与操作路径上，把一次更新（或刚对齐好、待确认的方案）翻译成直观的用户体验，并顺手做一次体验体检。

## 铁律（不可违反）

1. **严格只读，严禁改动**：禁止创建、编辑、删除任何文件，禁止执行会改变状态的写操作或顺手修代码；如发现体验问题，只写在建议里，绝不自作主张动手改。
2. **禁止程序员黑话**：面向“用这个产品的人”说话，不堆砌文件名、函数名、变量名、字段名、重构细节或技术术语（除非用户主动追问底层实现）。
3. **不抢跑、不破坏上游确认门禁**：若本 skill 是在 `clarify-first` 第 3 步最终总结之后、用户确认之前被调用的，汇报完用户视角预演后**依然停留在“等待用户确认或调整方案”的状态**，绝不因为跑完 `/user-view` 就直接开始写代码。
4. **实事求是，不硬挑刺**：所有描述必须基于真实代码、改动或已对齐的方案，不编造不存在的界面或交互；体验体检只在确实存在困惑、多余信息或操作绕路时指出，没有明显毛病就直说“整体很顺手”。

## 自动识别两种模式

调用 `/user-view` 时，先只读判断当前上下文，自动进入对应模式：

- **事后体检模式（改完后 / 发版前）**：当前仓库存在未提交改动、刚完成的分支提交或用户指定了改动范围时：
  1. 只读查看 `git status` / `git diff`（或指定 commit / 分支差异）以及涉及的界面与交互代码；
  2. 如果本地已有运行中的预览服务或可无侵入打开看一眼真实界面，顺手观察真实渲染效果（不要为了看一眼去改动项目配置或污染正式数据）；没有则基于真实代码还原画面。
- **事前预演模式（`clarify-first` 总结后、确认前 / 方案阶段）**：当前尚未改代码、对话中已有对齐好的需求或设计方案时：
  1. 结合刚对齐的方案和项目现有界面/交互代码，把“按这个方案做完后，用户实际会看到什么、怎么操作”完整预演出来；
  2. 重点提前揪出方案层面的体验隐患（如多点一步、信息过密、状态含义混淆等），帮助用户决定是直接确认开工，还是先微调方案。

## 输出结构（简洁、大白话）

按以下 4 块简洁输出（纯文字直接收尾，不反过来发起多轮采访）：

1. **一句话总览**：对普通用户来说，这次更新最直观的变化是什么。
2. **更新前 vs 更新后**：用用户能看到、点到、感受到的语言对比前后差异（无界面变化时，说明使用体验或输出行为的前后变化）。
3. **用户上手路径**：模拟普通用户从头走一遍涉及的画面与操作步骤（打开哪里 → 看到什么 → 点什么 → 画面/结果怎么反馈）。
4. **体验体检（潜在困惑与优化建议）**：站在挑剔用户的视角，指出可能让人看不懂、显得多余、文案生硬、破坏极简感或操作绕路的地方，并给出一句话改进建议；如无明显问题，直接说明暂无硬伤。

---
name: proto-worktree
description: >-
  ONLY activate this skill when the user explicitly invokes it by name
  ("proto-worktree") or explicitly asks to explore 2-3 UI/interaction variants
  in an isolated git worktree with an in-app switcher. Do NOT auto-trigger on
  ordinary prompts.
disable-model-invocation: true
---

# Proto Worktree（独立 Worktree 多方案原型对比）

本 skill 用于在**不污染当前主分支**的前提下，新开一个隔离的 `git worktree`，直接基于项目真实代码快速做出 2–3 套有本质差异的交互/界面方案，并挂载零侵入的悬浮切换器供用户实地体验与拍板。

## 铁律（不可违反）

1. **严禁改动当前工作区**：所有原型代码、临时 Mock 和切换器必须写在新建的独立 `git worktree` 与临时分支（`proto/<slug>`）内，绝对不修改用户当前所在的目录和分支。
2. **原型永不直接合并，正式开发新开干净功能 Worktree**：本 skill 的最终产出是**设计决策**，不是生产代码。绝不把原型分支直接 merge 或 cherry-pick 回主开发分支，也**不要在拍板后直接回到 `main` / 主工作区写代码**；拍板后应清理一次性原型 worktree，并基于干净基底**新开独立的功能 worktree（如 `feat/<slug>`）**按正式开发流程重写。
3. **拒绝“伪多方案”**：2–3 个变体必须在核心交互、信息架构或视觉布局上有本质区别，每个方案必须对应一条清晰的体验假设，不能只是换颜色或微调边距。
4. **零侵入切换器**：切换器必须做成页面角落的轻量悬浮条（同时支持按钮切换与 URL 参数如 `?proto=a/b/c`），不得为了放切换器去改造正式导航栏、主路由或全局状态树。
5. **速度优先，跳过工程仪式**：在原型 worktree 内不写单测、不做过度抽象、不苛求代码整洁与 lint，一切以最快在真实项目上下文中跑通体验为目标。

## 执行流程

### 第 1 步：收敛对比维度与 2–3 个差异化假设
- **若当前对话正处于未完成的 `clarify-first` 采访中途**：严禁直接跳过确认开干，也不要覆盖原采访主线；遵循 `clarify-first` 的铁律，默认只把本次 `proto-worktree` 需求记为当前问题的结论或确认后的交接动作，交还给 `clarify-first` 继续问完剩余主线并走完最终复述确认；只有当用户明确表示“放弃/暂停当前采访，现在立刻先做原型”时，才开始拉 worktree。
- 先只读了解目标页面/组件的项目现状（布局、样式体系、数据流）。
- 如果目标已清晰，先用极简大白话列出将要做的 **A / B / C 三个方案及其核心差异假设**，直接进入第 2 步。
- 如果用户还没说清到底要纠结哪一个决策点，最多追问 **1 个关键问题**再动手。

### 第 2 步：创建隔离 Worktree 并启动独立预览
- 基于当前分支新建独立 worktree 与临时分支，例如：
  `git worktree add -b proto/<slug> ../<repo>-proto-<slug> HEAD`
- 在新 worktree 中复用或安装最小必要依赖，使用**不同于主工作区的独立端口**启动开发服务器，确保可与原版页面并排对照。

### 第 3 步：基于项目现状实现多方案 + 悬浮切换器
- 尽量复用项目现有的真实组件、设计 Token 与真实数据流；仅在涉及写操作或不可用接口时做最小本地 Mock。
- 在页面角落挂载一个可折叠的悬浮切换器：
  - 清晰标注当前激活的方案名称（如 `A · 顶部抽屉` / `B · 侧边常驻` / `C · 弹层聚焦`）；
  - 附带一句话说明该方案的核心取舍；
  - 支持点击切换与 `?proto=a|b|c` 链接直达。

### 第 4 步：交付预览与对比说明
向用户简洁汇报：
- **预览地址**（含独立端口）及切换方式；
- **各方案核心差异、优缺点与个人推荐**；
- **Worktree 路径与分支名**，并明确提示“当前为一次性原型，体验后请告知选定方案或调整方向”。

### 第 5 步：拍板后清理原型并交接至独立功能 Worktree
- 如果用户还想微调某个变体，继续在当前原型 worktree 里快速迭代。
- 当用户明确拍板后：
  1. 输出一份可直接交给正式开发（如 `/poteto-mode`）的**设计决策摘要**：包含选定方案、关键交互与视觉细节、明确放弃的方向、可复用的参考片段位置（如有）。
  2. 清理一次性原型环境：停止原型开发服务器，执行 `git worktree remove <proto-path>` 并删除临时分支 `git branch -D proto/<slug>`。
  3. **在新建的干净功能 worktree 中开展正式开发**：严禁直接回到 `main` / 主工作区改代码；基于干净基底新建独立功能 worktree（例如 `git worktree add -b feat/<slug> ../<repo>-feat-<slug> HEAD`），将设计决策摘要和该 worktree 路径/分支交接给正式开发流程。开发与验收完成后**先停留在 `feat/<slug>` worktree 中等待用户实测**，收到用户明确指令（如“合并”）后再合并回主分支并清理该功能 worktree。
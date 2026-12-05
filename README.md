# Bobs Flow (`bobs-flow`)

面向日常开发的 AI Agent 需求对齐与决策工作流插件包。所有内置技能均配置 `disable-model-invocation: true`，仅在你主动调用时触发，平时不打扰正常对话。

## 包含的 Skills

| Skill | 定位 | 核心规则 |
| --- | --- | --- |
| `/clarify-first` | 先厘清，再动手 | 先用大白话复述需求 → 按需每次只问 1 个关键问题（分支追问必回主线、未确认前不被其他技能劫持）→ 再次大白话复述（含做什么、不做什么、验收与体验方式；新功能默认在独立 `feat/<slug>` worktree 开发）→ 开发完主动拉起隔离体验版并附上手指引，待确认合并后清理 worktree 并按需自动重打本地正式版。 |
| `/ask-only` | 单轮只答不改 | 允许只读查阅，严禁任何文件修改与副作用命令，也不做追问采访；仅对当前这一轮生效。 |
| `/proto-worktree` | 独立 Worktree 多方案原型对比 | 在隔离的 `git worktree` 中基于项目真实代码快速做出 2–3 套有本质差异的交互/界面方案并挂悬浮切换器；拍板后输出设计决策摘要、清理一次性原型，并交接至新建的干净 `feat/<slug>` 功能 worktree 正式开发（完成后主动拉起隔离体验版，等指令合并清理并按需自动重打本地正式版）。 |
| `/user-view` | 站在用户视角看更新 | 严格只读不改代码、去技术黑话；支持改完后结合改动/预览做用户视角体验体检，也支持在 `clarify-first` 总结后确认前做事前体验预演（不抢跑开工）。 |

## 目录结构

```text
bobs-flow/
├── plugin.json                  # Antigravity 原生插件清单
├── .claude-plugin/
│   └── plugin.json              # Claude Code 原生插件清单
├── assets/
│   └── logo.jpg                 # 插件图标
├── skills/
│   ├── clarify-first/SKILL.md
│   ├── ask-only/SKILL.md
│   ├── proto-worktree/SKILL.md
│   └── user-view/SKILL.md
├── LICENSE
└── README.md
```

## 安装方式

### Antigravity（推荐，整包插件安装）

```bash
git clone https://github.com/Bobs-k/bobs-flow.git ~/.gemini/config/plugins/bobs-flow
```

或放入 `~/.agents/plugins/bobs-flow` 后软链接到 `~/.gemini/config/plugins/bobs-flow`。安装后 Antigravity 自动识别并启用，可在 Customizations 页面一键开关。

### Claude Code / Codex / Cursor / Gemini CLI / Copilot / OpenCode

使用通用 Agent Skills CLI 一次安装全部 4 个 skill：

```bash
npx skills add Bobs-k/bobs-flow
```

或手动将 `skills/` 下的目录复制到对应工具的全局 `skills/` 目录。

## 使用示例

```text
/clarify-first 我想给现有项目加一个导出功能，但还没想清楚具体形式
/ask-only 只分析这段代码为什么报错，不要修改任何文件
/proto-worktree 在独立 worktree 里给我做 2-3 套筛选栏交互方案对比
/user-view 站在普通用户视角看看这次更新实际用起来怎么样
```

## License

[MIT](./LICENSE)

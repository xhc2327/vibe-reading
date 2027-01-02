# Vibe Reading

面向英文非母语研究者的交互式论文阅读 Skill：AI 负责导航与留痕，研究者负责独立阅读、思考、质疑和判断。不是一键摘要，也不是预录课程。

**AI navigates. You read, question, reason, and decide.**

## 选择你的入口 / Choose your guide

| 读者 / Role | 文档 / Document |
|---|---|
| 学习者 / Learner | [中文任务指南](./docs/usage-zh.md) · [English learner guide](./docs/usage-en.md) |
| Agent / 开发者 | [SKILL.md（执行入口）](./skills/vibe-reading/SKILL.md) · [交互流程](./skills/vibe-reading/references/interaction-workflow.md) · [笔记与迁移](./skills/vibe-reading/references/notes-and-transfer.md) |

## 快速开始 / Quick start

在支持 Agent Skills 的 Codex 中：

```text
$skill-installer Install the skill from https://github.com/xhc2327/vibe-reading-270101/tree/main/skills/vibe-reading
```

安装后开启新会话：

```text
$vibe-reading 我想用30分钟读懂这篇论文的研究方法。
```

已有同名 Skill？先备份、更新实际加载的原目录，而不是再装一份。仓库已更名为 `vibe-reading-270101`，Skill 仍叫 `vibe-reading`。完整安装及故障处理见 [学习者指南](./docs/usage-zh.md)。

## A day in Vibe Reading / 一次共读

![十二格故事板：英文非母语研究者独自精读困难，使用 Vibe Reading 确定目标、备课脑图、自主阅读与实时讨论，再将思考保存为卡片评论，最终形成自己的研究观点](./assets/vibe-reading-storyboard.png)

**从读不下去，到真正读进去。**

| 阶段 | 学习者 | Agent |
|---|---|---|
| 1. 目标 | 明确目的、时间与优先级 | 规划阅读路线 |
| 2. 备课 | 必要时提供 PDF 或权限 | 准备原文定位、摘录及脑图并核验 |
| 3. 共读 | 独立读原文、提问、表达判断 | 逐段导航、按需解释、核对证据 |
| 4. 留痕 | 确认值得保留的洞见 | 在对应源文卡片中整理评论并校验保存 |

完整 native 工作流需要授权的 PDF、本地文件/桌面访问及支持外部 Agent 拆书的 MarginNote 5。没有相应工具时仍可用页码导航和聊天笔记。2027-01-02 已完成 Mac/Codex 两页模拟论文的原生 MarginNote 5 任务包、8 条原文定位、脑图导入、回源与原卡评论实测；跨设备真实研究阅读仍待验证。不承诺自动授予权限或无条件后台运行。

## Repository structure

```text
README.md
docs/
├── usage-zh.md
└── usage-en.md
skills/vibe-reading/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── interaction-workflow.md
    └── notes-and-transfer.md
assets/vibe-reading-storyboard.png
zh.md
en.md
```

## The Five Wins / 五胜论
- [中文版](./zh.md)
- [English](./en.md)

**试用后欢迎留言 / Tried it? [Leave a quick note](https://github.com/xhc2327/vibe-reading-270101/issues/1).**

By **ChaoXihuan**.

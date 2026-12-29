# Vibe Reading

> **AI 是导航者，研究者握方向盘。**  
> **The AI is the navigator. The researcher holds the steering wheel.**

面向英文非母语研究者的交互式论文阅读 Skill。帮助读者理解英文期刊的论证结构、形成自己有证据的观点，并将洞见应用于未来研究。它不是 AI 摘要生成器，也不是预录课程。

A two-agent workflow: Skydive (or a source-mapping assistant) maps the paper, Dot (or an interactive reading partner) guides the discussion, and the researcher does the thinking.

[中文使用指南](#中文使用指南) · [English user guide](./docs/usage-en.md) · [Skill](./skills/vibe-reading/SKILL.md)

## A day in Vibe Reading / 一次共读

![十二格故事板：英文非母语研究者独自精读困难，使用 Vibe Reading 确定目标、备课脑图、自主阅读与实时讨论，再将思考保存为卡片评论，最终形成自己的研究观点](./assets/vibe-reading-storyboard.png)

**从读不下去，到真正读进去。** 第一排：时间投入很多却无法形成理解；第二排：确定目标与准备带原文链接的脑图；第三排：AI 指路、研究者独立阅读并提出问题；第四排：原卡评论、独立复述，以及将洞见迁移到自己的研究。

*An original conceptual illustration, not a screenshot of actual app interfaces. The timer symbolizes the broader reading session; individual reading stops are typically 2–4 minutes.*

## 中文使用指南

### 适合谁？

- 英文非母语、需要精读英文期刊的研究生、博士申请者和研究者。
- 阅读投入时间很多，却难以掌握论文整体逻辑、形成自己的判断或迁移到自己研究中的人。
- 想把原文、脑图和 AI 实时讨论结合起来，同时保留独立阅读、提问和判断的人。

### 四步工作流

| 阶段 | AI 做什么 | 研究者做什么 | 产出 |
| --- | --- | --- | --- |
| 1. 确定阅读目标 | 规划阅读路线、重点、页码与时间 | 确认目标、优先级 | 阅读导航 |
| 2. 通用拆书 | 依据原文准备高亮、摘录、批注和脑图 | 核对目标 | 可回源的脑图 |
| 3. 共读导航 | 指路、交代前后逻辑、回答问题 | 自主阅读、表达理解和质疑 | 独立理解、实时讨论 |
| 4. 整理笔记 | 将讨论写入已有卡片的评论 | 选择值得保存、迁移的内容 | 可追溯的知识地图 |

### 准备条件

- 支持 Agent Skills 的 Codex / ChatGPT 桌面端，或其他兼容 Agent。
- 合法可访问的英文论文 PDF。
- 完整原文高亮、通用拆书、脑图与卡片评论需要 MarginNote 5、外部 Agent 拆书功能，以及已授权的本地电脑/文件访问。如没有 MarginNote，可用聊天中的精确页码和结构化笔记继续阅读。
- 本 Skill 是指令和参考文档，不运行后台录音，不自动赋予电脑访问权限，也不要求单独 API Key。

### 安装方式（Codex）

**方式 A：交给 Skill Installer**

在 Codex 中输入：

```text
$skill-installer Install the skill from https://github.com/xhc2327/vibe-reading/tree/main/skills/vibe-reading
```

**方式 B：手动安装（macOS/Linux）**

```bash
git clone https://github.com/xhc2327/vibe-reading.git
mkdir -p "$HOME/.agents/skills"
# 已装有同名 Skill 时，先备份再更新，避免重复安装。
test ! -e "$HOME/.agents/skills/vibe-reading" && \
  cp -R vibe-reading/skills/vibe-reading "$HOME/.agents/skills/vibe-reading"
```

新版 Codex 的用户级 Skill 目录通常为 `~/.agents/skills/`，项目级为 `.agents/skills/`。如果你的桌面版本已经从其他目录加载同名 Skill，请更新已发现的目录，而不是再装一份。若未显示，重启 Codex。参考 [OpenAI 官方 Skill 文档](https://learn.chatgpt.com/docs/build-skills)。仓库提供独立 Skill 源文件，并非已在插件商店上架的插件。

### 启动共读

先打开想学习的论文，或把可访问的 PDF 提供给 Agent。授予其完成当前任务所需的文件与桌面访问权限。示例：

```text
$vibe-reading 带我读这篇英文论文。目标：理解作者如何用多模态数据
识别自我调节学习过程，并判断如何迁移到自己的研究。总时间 60 分钟。
请先确认目标，提前生成 MarginNote 高亮和脑图，然后按四步共读。
```

也可通过 Skill 选择器或 @Vibe Reading（具体取决于客户端）调用。

### Step 1｜确定阅读目标

明确要解决什么问题、目前理解到哪里、愿意花多少时间。AI 根据原文规划哪些章节必读、哪些可略过，给出页码、论证作用与时间估计。确认目标后才进入备课。

### Step 2｜MarginNote 通用拆书

提前准备原文高亮、摘录、批注与脑图。优先从本地文献库找正确 PDF，保留不改动的原件。MarginNote 5 的实测流程：

1. 文档 → 目录 → 更多菜单 → AI 拆书 → MarginNote CLI → 其它方式 → 导出任务包给外部 Agent。
2. 选择 **通用拆书**、**按文字内容定位**，确定页码范围。
3. Agent 读取当前任务包的 `TASK.md`、`source.json`、`manifest.json` 和 `OUTPUT-CONTRACT.md`；按契约生成 `result.md`。不修改原始任务数据。
4. 由 MarginNote 导回，核验脑图层级、真实高亮、摘录与回源链接。准备完成后才开始共读。已导入的任务不重复导入。

界面名称可能随版本变化。高亮是阅读路标，不是把整篇论文提前替你总结完。

### Step 3｜共读导航：你读，AI 指路

每轮执行以下小循环：

1. **导读（20–40 秒）**：AI 告诉你具体页码、标题、段落或图表、为什么现在读、它承接前文什么、要通往哪里。给少量关键词，不提前讲完整段。
2. **自主阅读（2–4 分钟，按难度调整）**：读完整英文原文，而非只看高亮。AI 安静等待，你随时可以打断提问。
3. **讨论**：你可以问生词、语法、研究方法，或者分享理解、批判性观点。AI 核对原文，不把自己的推断冒充作者的结论。普通段落无需强制答题。
4. **继续**：你说“读完了”或“继续”，AI 再导航下一站，说明前后论证关系。已读内容不重复。

例如，某段作者仅指出把行为数据解释为理论构念很难，却没有解释原因。读者可以把这个疑问留下，接下来带着问题读作者的编码及效度验证。

### Step 4｜将讨论写进已有卡片评论

找对应原文卡片 → **卡片 → 编辑卡片 → 添加评论**。不新增与主题并列的重复讨论分支，保持原始地图结构及回源链接。

分别记录：

- **研究内容**：研究问题、理论、设计、方法、数据和结果。
- **作者观点**：作者明确主张与原文依据。
- **AI 解释**：概念解释、实例、批评或推断。
- **我的观点 / 问题**：研究者真实表达的质疑、判断、待验证问题。
- **对于我的研究**：具体可移植的理念、方法、证据，以及需要验证或不能直接迁移的边界。

阅读结束可先独立总结关键 takeaway，再做 5–10 分钟英文讨论与研究迁移。记录实际覆盖范围、未解决的问题，标注何处待继续。

### 常见问题

- **没有电脑控制权限？** 仍可以使用页码/章节/图表导航及聊天笔记，不能声称保存了原生标注。
- **拆书结果没有显示？** 检查任务包、原文锚点及导入结果，避免重复导入。
- **电脑控制卡顿？** 使用提前备好的高亮和明确阅读路标，保留实时对话，不另开网页阅读器或使用预录讲解替代。
- **AI 讲太多？** 直接说“先给我导航，我自己读，读完再讨论”。
- **何时算完成？** 你能独立复述作者的论证、提出有依据的质疑或观点，并判断具体研究迁移。页数和笔记量不是学习成效。

## Repository structure

```text
skills/vibe-reading/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── interaction-workflow.md
    └── notes-and-transfer.md
docs/usage-en.md
assets/vibe-reading-storyboard.png
zh.md
en.md
```

## The Five Wins / 五胜论

- [中文版 · Vibe Reading 五胜论](./zh.md)
- [English · The Five Wins of Vibe Reading](./en.md)

By **ChaoXihuan**.

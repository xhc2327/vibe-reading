# Vibe Reading

> **AI 是导航者，研究者握方向盘。**  
> **The AI is the navigator. The researcher holds the steering wheel.**

面向英文非母语研究者的交互式论文阅读 Skill。帮助读者理解英文期刊的论证结构、形成自己有证据的观点，并将洞见应用于未来研究。它不是 AI 摘要生成器，也不是预录课程。

A two-agent workflow: Skydive (or a source-mapping assistant) maps the paper, Dot (or an interactive reading partner) guides the discussion, and the researcher does the thinking.

[中文使用指南](#中文使用指南) · [English user guide](./docs/usage-en.md) · [Skill](./skills/vibe-reading/SKILL.md)

**试用后欢迎随手留言 / Tried it? [Leave a quick note](https://github.com/xhc2327/vibe-reading/issues/1).** 无需报名或正式测试。

## A day in Vibe Reading / 一次共读

![十二格故事板：英文非母语研究者独自精读困难，使用 Vibe Reading 确定目标、备课脑图、自主阅读与实时讨论，再将思考保存为卡片评论，最终形成自己的研究观点](./assets/vibe-reading-storyboard.png)

**从读不下去，到真正读进去。** 第一排：时间投入很多却无法形成理解；第二排：确定目标与准备带原文链接的脑图；第三排：AI 指路、研究者独立阅读并提出问题；第四排：原卡评论、独立复述，以及将洞见迁移到自己的研究。

*An original conceptual illustration, not a screenshot of actual app interfaces. The timer symbolizes the broader reading session; individual reading stops are typically 2–4 minutes.*

## 中文使用指南

### 适合谁？

- 英文非母语、需要精读英文期刊的研究生、博士申请者和研究者。
- 阅读投入时间很多，却难以掌握论文整体逻辑、形成自己的判断或迁移到自己研究中的人。
- 想把原文、脑图和 AI 实时讨论结合起来，同时保留独立阅读、提问和判断的人。

### 你和 AI 如何配合：四步工作流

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

### 安装后，只需要告诉 AI 你想读什么

这是面向用户的完整体验，而不是一份需要你手动执行的操作清单。

打开 Codex 或支持该 Skill 的 Dot，对它说：

```text
我想读《这篇论文的标题》。
```

也可以把 PDF 直接提供给 AI。如果 Skill 未被自动识别，显式调用 `$vibe-reading`（或界面中的 Skill 选择器）。第一次使用时，必要的电脑、文件和 MarginNote 访问权限仍需由你授权。

**此后 AI 会负责导航、准备、定位、归档。你只需确认目标、自己读、随时讨论。** 阅读结束告诉 AI「今天读到这里」，它便可以继续整理评论，你无需在旁边指导每一次点击。

### Step 1｜AI 和你确认阅读目标

你只需要说想读的论文或研究兴趣。AI 先了解你希望解决什么问题、愿意花多少时间，并根据论文结构建议必读章节、页码、论证作用、预计时长和略读范围。你确认或调整目标，AI 再继续。

- **你需要做：** 说出或确认阅读目标。
- **AI 负责：** 找到已授权的论文、规划阅读顺序和时间。
- **产出：** 一条符合你研究目标的阅读路线。

### Step 2｜AI 自主打开 MarginNote，完成备课

你可以去做其他事情。AI 在已授权的本地环境中优先找现有论文，打开正确的 PDF 与学习集，保留原件。它自行执行通用拆书、读取导出的任务包、写入 `result.md` 并导回，形成原文高亮、摘录、中文批注和脑图关系。它还要核验回源链接与高亮是否真正显示，确认备课完成后再叫你回来，而不是在讲解时让你等它勾画。

- **你需要做：** 等 AI 通知备课完成；如缺少论文或权限，提供文件或授权。
- **AI 负责：** MarginNote 的所有常规操作，包括导出、读取、生成、导入与核验。
- **产出：** 完整论文与可回溯原文的脑图。

<details>
<summary>AI 背后的操作细节（开发者与故障排查参考，用户无需照做）</summary>

MarginNote 5 的实测路径：文档 → 目录 → 更多菜单 → AI 拆书 → MarginNote CLI → 其它方式 → 导出任务包给外部 Agent → 通用拆书 → 按文字内容定位。AI 根据本次任务包的 TASK.md、source.json、manifest.json 和 OUTPUT-CONTRACT.md 生成 result.md，再导回正确的学习集；它不修改源数据，也不重复导入已完成的任务。名称可能随版本变化。

</details>

### Step 3｜AI 带你进入共读导航

AI 把论文呈现给你，每次告诉你下一站在哪里：哪一页、哪一段、为什么读、它和前后论证有什么关系。它提供少量关键词以及建议阅读时间，随后保持安静，让你真正自己读英语原文。

每轮：**AI 导读（20–40 秒） → 你独立阅读（通常 2–4 分钟） → 自由讨论 → AI 导航下一站。** 你可以随时打断、提问、表达自己的理解或质疑；说「读完了」「继续」便进入下一段。无需每段作答，更不用自己操控 AI 的界面。

- **你需要做：** 阅读原文、思考、提问或告诉 AI 读完了。
- **AI 负责：** 定位与导航、逻辑衔接、解释难点、核对证据、记录讨论。
- **产出：** 独立理解论文，而不是只听 AI 摘要。

### Step 4｜阅读结束，AI 自主整理笔记

你告诉 AI 阅读结束，可以离开阅读界面。在电脑仍可连接、任务继续执行且有权限的条件下，AI 会依据共读讨论，把新内容整理到对应的原有 MarginNote 卡片**内部评论**，保留原文高亮、回源和脑图结构，不创建重复平行分支。它完成后核验保存结果，才报告完成。无需你去点击「添加评论」或复制聊天记录。

AI 分类保存五种信息：

- **研究内容**：研究问题、理论、设计、方法、数据、结果。
- **作者观点**：作者明确主张与原文依据。
- **AI 解释**：概念解释、实例、批评或推断。
- **我的观点 / 问题**：你真正提出的质疑、判断、待验证问题。
- **对于我的研究**：可以迁移的理念、方法与适用边界。

阅读完整篇论文后，可先独立总结关键 takeaway，再做 5–10 分钟英文讨论和研究迁移；它们不是手动操作要求。

### 自动化范围

这是 Skill 所定义的目标体验。MarginNote 通用拆书、源文链接、共读导航和原卡评论已分别在实际阅读中验证；尚未完成跨设备、全新安装至阅读笔记完成的完整端到端测试。它依赖 Agent 可加载 Skill、识别和访问 PDF、使用桌面操作与文件权限，以及 MarginNote 版本支持。系统授权、必要的登录或真正需要人工接管的步骤仍可能需要用户处理；普通 UI 操作由 AI 承担。如果电脑断开或应用不支持，AI 应告知阻塞、保留待整理内容而非伪称自动完成。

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

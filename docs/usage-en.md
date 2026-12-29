# Vibe Reading — User Guide

[中文指南](../README.md) · [Skill source](../skills/vibe-reading/SKILL.md)

Vibe Reading is a reusable reading workflow for researchers whose first language is not English. You may spend hours reading a paper and still struggle to reconstruct its argument, develop your own view, or apply an insight to your research. The skill supports that work rather than doing the thinking for you.

**AI navigates. You read, question, reason, and decide.**

[See the twelve-panel storyboard](../assets/vibe-reading-storyboard.png): an original illustration of the reader's struggle, four-stage workflow, and learning outcome.

## Requirements and installation

Use Codex/ChatGPT desktop or a compatible Agent Skills environment, and a paper PDF you can lawfully access. The full native workflow needs MarginNote 5, its external-agent Book Breakdown feature and authorized local computer/file access. This skill is a folder of instructions and references, not a background audio listener or an automatic permission grant.

In Codex, ask the installer:

```text
$skill-installer Install the skill from https://github.com/xhc2327/vibe-reading/tree/main/skills/vibe-reading
```

Or clone and copy the complete folder:

```bash
git clone https://github.com/xhc2327/vibe-reading.git
mkdir -p "$HOME/.agents/skills"
test ! -e "$HOME/.agents/skills/vibe-reading" && \
  cp -R vibe-reading/skills/vibe-reading "$HOME/.agents/skills/vibe-reading"
```

If the same skill is installed, back it up and intentionally update it; do not install duplicate versions. A project can use its `.agents/skills/` directory instead. Consult the [official skill documentation](https://learn.chatgpt.com/docs/build-skills) for your client. Restart Codex if it does not appear. This is a standalone skill, not a published plugin.

## Start

Open or attach the file. Try:

```text
Use $vibe-reading to help me understand how this study uses multiple streams of learner data
to infer self-regulated learning processes. I have 60 minutes. Start with my reading goal,
prepare the MarginNote map, navigate independent reading, and organize our discussion
as comments on the relevant cards.
```

## Four stages

### 1. Set the reading goal

State your objective, existing knowledge and available time. The assistant plans the priority passages, argument roles, page numbers, time estimates and stopping point. Confirm the goal before moving to preparation.

### 2. Prepare a source-linked map

If using MarginNote 5, find the paper in the existing local library before downloading another copy. Preserve the archived original. In the document contents menu, open AI Book Breakdown → MarginNote CLI → Other Methods → Export task bundle for an external agent. Choose General Book Breakdown and text-based source anchors. The names may vary by app version/language.

The agent reads the specific TASK.md, source.json, manifest.json and OUTPUT-CONTRACT.md, then produces result.md with exact source excerpts, concise supporting notes and an argument-based card hierarchy. Import the result through MarginNote; verify highlights, excerpts, map relationships, and return-to-source. Never import the same completed bundle twice.

### 3. Co-reading navigation

- **Route (20–40 seconds):** the AI identifies the page, passage, argument role, connections to previous/next sections, and a few key terms.
- **Independent reading (2–4 minutes, flexible):** read the complete English passage yourself, not only the highlights. AI stays quiet; interrupt whenever needed.
- **Discussion:** ask questions, explain your understanding or challenge the author. AI clarifies difficult terms and checks the evidence, without turning speculation into findings or requiring a quiz on every paragraph.
- **Next stop:** say “finished” or “continue”; AI guides you to the next meaningful passage and explains the transition.

For example, if an article says behavioral data are hard to interpret without explaining why, record your question and revisit it in the methods and validation sections.

### 4. Organize discussion as card comments

Select the existing source-linked card → Card → Edit Card → Add Comment. Save insights **inside** the existing card rather than creating parallel duplicate branches. Label research content, author viewpoint, AI explanation, my actual viewpoint/question, and relevance to my research. Mark unresolved questions and retain source links. Check that the comment was saved.

After a completed paper, articulate your takeaway and criticism first. Optionally discuss it in English for 5–10 minutes and identify a specific research implication: borrow, adapt and validate, or do not transfer.

## What success looks like

You can independently explain the main research problem and argument, identify a meaningful question or limitation, and articulate a concrete research implication grounded in evidence. A large collection of AI-generated highlights is not the same as learning.

If computer control is unavailable, use precise page and section locators and keep source-indexed notes in chat; never pretend an annotation has been saved. If import fails, verify the current bundle contract and report what remains unsaved. Preserve the live, interruptible dialogue instead of using a prerecorded lecture.

[Return to README](../README.md) · [Detailed workflow reference](../skills/vibe-reading/references/interaction-workflow.md)

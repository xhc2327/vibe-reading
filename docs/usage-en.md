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

## How to use it: just tell AI what you want to read

After installation, tell your connected agent:

```text
I want to read [paper title].
```

If the paper is unavailable, provide an authorized PDF. If the skill is not automatically selected, invoke `$vibe-reading` explicitly. Grant only the necessary local application/file permissions when asked. **You do not need to manually execute the four-stage procedure.** AI takes care of the mechanics; you define the goal, read, think and discuss.

## What the agent does for you

### 1. AI confirms your reading goal

AI asks what you want to learn and how much time you have, then proposes a route through the paper's argument with page locators, priorities and a stopping point. You confirm or adjust the goal; the agent proceeds.

### 2. AI independently prepares MarginNote

While you attend to other things, the agent locates the authorized source PDF, opens the correct study collection, executes the general book-breakdown workflow, writes the exported bundle's result.md and imports it. It verifies original highlights, linked excerpts, concise notes, and mind-map relationships before inviting you to return.

The agent handles routine clicks, file processing and import. A user need only supply missing source access or approve permissions where genuinely necessary. The tested implementation is in the [workflow reference](../skills/vibe-reading/references/interaction-workflow.md#2-prepare-the-reading-map); it is not a manual checklist for the reader.

### 3. AI navigates your independent reading

AI brings you to the complete paper. At each stop it indicates the exact page and passage, the author's purpose, its relation to previous/next arguments, and a suggested reading time. It stays quiet while you read (usually 2–4 minutes for a meaningful unit). You can interrupt at any time, ask questions, explain interpretations, or challenge the author's evidence. AI checks the source and answers, then navigates to the next stop when you say “finished” or “continue.”

**AI provides the route. You hold the steering wheel.**

### 4. AI organizes the discussion after the session

When you say you are finished, AI can continue with the note organization while you step away, provided the session/task remains active and the authorized computer is connected. It finds the existing source-linked card and adds the new discussion as comments inside that card, not as duplicate branches. It verifies that the comments and original-source links remain intact before reporting completion.

The five information categories are research content, author viewpoint, AI explanation, your actual viewpoints/questions, and conditional relevance to your own research. Unresolved questions stay open. After a completed paper, independently articulate a takeaway; optional English discussion and research transfer can follow.

## Automation scope

This is the intended user experience. Native book breakdown, source-linked cards, co-reading navigation, and native card comments have been individually demonstrated, but a fresh-install end-to-end test across other users and devices is still pending. Successful automation depends on the agent being able to load the skill, access the paper and connected computer, and operate a compatible MarginNote version. Required security approvals or true manual takeover still apply. If the connection fails or a feature is unavailable, AI should report what remains unsaved and preserve source-indexed notes rather than claim completion.

## What success looks like

You can independently explain the main research problem and argument, identify a meaningful question or limitation, and articulate a concrete research implication grounded in evidence. A large collection of AI-generated highlights is not the same as learning.

If computer control is unavailable, use precise page and section locators and keep source-indexed notes in chat; never pretend an annotation has been saved. If import fails, verify the current bundle contract and report what remains unsaved. Preserve the live, interruptible dialogue instead of using a prerecorded lecture.

[Return to README](../README.md) · [Detailed workflow reference](../skills/vibe-reading/references/interaction-workflow.md)

# Vibe Reading — User Guide

[中文指南](./usage-zh.md) · [Skill source](../skills/vibe-reading/SKILL.md)

Vibe Reading is a reusable reading workflow for researchers whose first language is not English. You may spend hours reading a paper and still struggle to reconstruct its argument, develop your own view, or apply an insight to your research. The skill supports that work rather than doing the thinking for you.

**AI navigates. You read, question, reason, and decide.**

[See the twelve-panel storyboard](../assets/vibe-reading-storyboard.png): an original illustration of the reader's struggle, four-stage workflow, and learning outcome.

## Requirements and installation

Use Codex or another environment that actually supports loading Agent Skills, and a paper PDF you can lawfully access. The full native workflow needs MarginNote 5, its external-agent Book Breakdown feature and authorized local computer/file access. This skill is a folder of instructions and references, not a background audio listener or an automatic permission grant.

In Codex, ask the installer:

```text
$skill-installer Install the skill from https://github.com/xhc2327/vibe-reading-270101/tree/main/skills/vibe-reading
```

Or clone and copy the complete folder:

```bash
git clone https://github.com/xhc2327/vibe-reading-270101.git
cd vibe-reading-270101
SKILLS_DIR="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$SKILLS_DIR"
if [ ! -e "$SKILLS_DIR/vibe-reading" ]; then
  cp -R skills/vibe-reading "$SKILLS_DIR/vibe-reading"
else
  printf '%s\n' 'Already installed: back up and update the existing skill in place.'
fi
```

If the same skill is installed, ask the agent to locate the currently loaded folder, back it up and update its complete contents in place, including references and UI metadata. Some clients use ~/.agents/skills or a project-level folder instead; use the directory actually discovered. Start a new conversation or restart if discovery fails. The repository was renamed, but the invocation remains `$vibe-reading`. Consult the [official skill documentation](https://learn.chatgpt.com/docs/build-skills). This is a standalone skill, not a published plugin.

## How to use it: just tell AI what you want to read

After installation, tell your connected agent:

```text
I want to read [paper title].
```

If the paper is unavailable, provide an authorized PDF. If the skill is not automatically selected, invoke `$vibe-reading` explicitly. Grant only the necessary local application/file permissions when asked. **You do not need to manually execute the four-stage procedure.** AI takes care of the mechanics; you define the goal, read, think and discuss.

## Your tasks as the learner

- State what you want to understand, your available time and the paper or authorized PDF.
- Read the complete original passage at each stop, not only the highlighted words. Interrupt with "pause", "explain this term", "I disagree", or "continue".
- At the end, explain the argument and evidence in your own words; identify one question or limitation, and a possible research application if relevant. Say when you have no conclusion yet.
- Confirm what should be recorded and where to resume. Optional: a 5–10-minute English discussion after finishing the paper; one question at a time.

You do not have to click through the app, manage task bundles or prepare the notes. Those are **the agent's** responsibilities. The separate [agent instructions](../skills/vibe-reading/SKILL.md) describe how to execute them.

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

## Installation troubleshooting

If the installer reports `CERTIFICATE_VERIFY_FAILED`, this is an HTTPS trust-chain issue, not a Skill-format error. Do not disable certificate verification. Ask the agent to use the system trust store or an already installed trusted CA bundle. For a Codex installation with `certifi` available, this example sets the CA bundle only for the current command (ensure the target does not already contain this skill):

```bash
SSL_CERT_FILE="$(python3 -c 'import certifi; print(certifi.where())')" \
  python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --url https://github.com/xhc2327/vibe-reading-270101/tree/main/skills/vibe-reading
```

Locate actual client/Python paths if they differ. If the network is blocked, retrieve the complete folder via an authorized GitHub connection and install it locally. Back up and update an existing copy in place.

## Automation scope

This is the intended user experience. Native book breakdown, source-linked cards, co-reading navigation, and card comments have been individually demonstrated. On 2027-01-02, a two-page synthetic test on Mac verified native task export, eight exact source anchors, map import, cross-page return to source, and an in-card comment saved and read back; the Codex fallback flow was also tested. Real research reading across other users and devices is still pending. Successful automation depends on the agent being able to load the skill, access the paper and connected computer, and operate a compatible MarginNote version. Required security approvals or true manual takeover still apply. If the connection fails or a feature is unavailable, AI should report what remains unsaved and preserve source-indexed notes rather than claim completion.

## What success looks like

You can independently explain the main research problem and argument, identify a meaningful question or limitation, and articulate a concrete research implication grounded in evidence. A large collection of AI-generated highlights is not the same as learning.

If computer control is unavailable, use precise page and section locators and keep source-indexed notes in chat; never pretend an annotation has been saved. If the default app bundle folder cannot be read, the agent should choose an authorized accessible local export folder via the native picker, import only the completed bundle, and restore temporary export preferences when appropriate. If import fails, verify the current bundle contract and report what remains unsaved. Preserve the live, interruptible dialogue instead of using a prerecorded lecture.

[Return to README](../README.md) · [Detailed workflow reference](../skills/vibe-reading/references/interaction-workflow.md)

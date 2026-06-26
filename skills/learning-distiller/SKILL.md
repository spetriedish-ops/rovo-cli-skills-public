---
name: learning-distiller
description: Turn one of the author's Learning Journal or AI Diary entries (or any captured learning) into a single engaging, illustrated micro-nugget asset for her teammates — not a wall of text. Drafts in the author's voice, applies real code-based diagrams as learning tools, publishes an editable Confluence version for her red pen, and tightens her voice profile from her edits. Use whenever the author wants to distill a learning into a shareable enablement asset, or asks to "make a nugget/asset out of" something she learned.
---

# Skill: Learning Distiller

Converts a single learning into one **engaging, illustrated micro-nugget** that respects the reader's time. Built from a proven experiment (June 2026): Rovo carries voice + structure + first draft; the author adds audience judgment + domain expertise. That division of labor is the point — do not try to remove the author from the audience/expertise layer.

## ⚠️ Read the shared reference first
**`~/ai_work/enablement-lab/enablement-shared.md`** holds the common machinery for both enablement skills: calibration files (VOICE.md, EXPERIMENT-LOG.md), the anti-slop principle, voice patterns, the ⛔ hard "It's not X, it's Y" rule, the core draft→red-pen→diff loop, Confluence/Jira mechanics, shared guardrails, and the sibling map. Read it every run. This file covers ONLY what's unique to learning-distiller.

## What's unique to this skill

### Output format: illustrated micro-nugget (the page)
- Build visuals with the shared **Visual Asset Toolkit** (SVG / Mermaid / self-contained click-through HTML — see enablement-shared.md). Every diagram must teach, not decorate.
- Deliverables: a **self-contained HTML page** (hero format, opens in a browser) **and** an **editable Confluence version** for the author's red pen.
- **Page structure:** kicker → title → one-line lede → **lens / Key Concept panel** → short "what's happening" → **diagram(s)** with captions → "why it matters" cells → **so-what / takeaway** tied to the author's world (SE / Fortune 50 / customer conversations).
- Keep it to a **~2-minute read. One concept** per nugget.

### Workflow notes specific to this skill
- Follow the **core loop** in enablement-shared.md. Additions:
  - When **running autonomously**, state your reasoning for the entry you picked.
  - Produce **both** the interactive HTML and the editable Confluence HTML, with real diagrams.
  - **No Jira tracking by default** — this is a standalone asset, not a tracked program episode.
  - Serve the HTML locally if the author wants to experience the interactive version.

### When to hand off
If a distilled asset proves valuable enough to belong **in the SE AI Upleveling curriculum**, it graduates into a full `nugget-builder` episode (gets a talk track, visual map, <PROJECT_KEY> tracking).

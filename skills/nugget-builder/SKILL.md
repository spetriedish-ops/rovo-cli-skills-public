---
name: nugget-builder
description: Build and manage "nuggets" for the author's SE AI Upleveling program — short, progressive Loom enablement videos that teach AI from the ground up to the Strategic SE team (run as part of SAIL). Use to scope a new nugget, draft its full package (talk track + visual map + production checklist) in the house template/style, publish it as a child page under the planning doc, track it in Jira (<PROJECT_KEY>), and keep the build tracker in sync. Also use when deciding whether a piece of the author's work could become a program nugget.
---

# Skill: Nugget Builder

Helps the author produce **nuggets** — short (3–7 min) Loom enablement videos for the **SE AI Upleveling** program. The program teaches AI from absolute fundamentals up to AI-native ways of working, for the Strategic SE team, run as part of SAIL and sponsored by [skip-level sponsor]. Program goal: **remove fear, build a safe-to-learn culture, and move the team from embedded Rovo into the CLI.**

## ⚠️ Read the shared reference first
**`~/ai_work/enablement-lab/enablement-shared.md`** holds the common machinery for both enablement skills: calibration files (VOICE.md, EXPERIMENT-LOG.md), the anti-slop principle, voice patterns, the ⛔ hard "It's not X, it's Y" rule, the core draft→red-pen→diff loop, Confluence/Jira mechanics + gotchas, shared guardrails, and the sibling map. Read it every run. This file covers ONLY what's unique to the nugget program. (The broader `sail-ideation` skill may call this one and vice-versa.)

## What's unique to this skill

### Key locations (verify before acting; IDs can change)
- **Planning doc (parent page):** "SE AI Upleveling — Planning Doc", page id `<PLANNING_DOC_ID>`, in the author's personal space `~YOUR_PERSONAL_SPACE_KEY` on `YOUR_SITE.atlassian.net`. Nuggets are published as **child pages** of this.
- **Nugget Template (clone me):** page id `<TEMPLATE_ID>` — the canonical structure.
- **Existing nuggets:** 0a Foundational AI Concepts (`<NUGGET_0A_ID>`, recorded), 0b The Words Atlassian Uses (`<NUGGET_0C_ID>`, draft), 0c The Two Worlds / why the CLI changes everything (`<NUGGET_0D_ID>`, draft).
- **Jira tracking:** subtasks under **<PROJECT>-<N>** (project <PROJECT_KEY>, "<your Jira project>"), type **"Sub-task"**. Existing: <PROJECT>-<N> (0a), <PROJECT>-<N> (0b), <PROJECT>-<N> (0c).
- **Reference research:** `research-reports/<agent-vs-harness-report>.md` (agent vs. harness, the two worlds, dev-tool origin story) — drop-in source material for Tier 0 / Tier 1.

### Nugget design principles (house style — on top of shared voice patterns)
- **Assume zero prior knowledge.** "I don't know this yet" is the normal starting point, never "you should already know this."
- **One concept per nugget.** Defer adjacent ideas with explicit forward-references.
- **Lead with a relatable hook** — a shared, slightly painful experience that pivots into the concept.
- **Land one "ah-ha."**
- **Honest limits, framed as "why technique matters,"** never "this is bad."
- **Tee up the next nugget** so the series feels intentional.
- **"So what" for SEs:** tie back to customer credibility or daily work.

### Recurring devices that have worked (reuse where they fit)
- **"Brilliant contractor with amnesia"** for *context*.
- **"Same agent, different harness, different ceiling"** for embedded vs. CLI.
- **"Which world?"** (platform vs. harness) as the de-confusion habit for overloaded terms.
- **Empathetic-honest "early mover" framing** for Atlassian's confusing vocabulary (named things before the industry standardized → some renames, blurred terms). Never cynical about the product.
- **"You're early"** empowerment framing for the dev-tool → knowledge-worker pivot (Codex, Claude Code, early Rovo CLI).

### The nugget package structure (mirror the template exactly)
Build each nugget page in this order (load `confluence-content` for HTML rules):
1. **Header panel** (custom panel, clapper emoji, color `#5B5BD6`): title, owner, date, one-line purpose.
2. **Nugget metadata table** — Nugget #, Tier, Title, One-liner, So-what (for SEs), Audience, Target length, Prereqs, Sets up, Status (lozenge).
3. **Talk track** — a delivery-note info panel, then the full spoken script inside a `<details>` collapsible, with **timed beats** in brackets (e.g., `[2:50 — the ah-ha]`).
4. **On-screen / visual map + built visuals** — a table mapping each timestamp to what's on screen, **AND the actual visual assets built** using the shared **Visual Asset Toolkit** (SVG/Mermaid diagrams + a self-contained click-through scene deck synced to the talk-track beats). The map is the plan; the deck is the deliverable. Build it to serve both lifecycles: a **recording companion** the author advances while narrating, and a lightly-captioned **standalone self-serve** version that stands alone without the video.
5. **Optional quick-reference table** for dense concepts (doubles as a payoff slide).
6. **Production checklist** — task list: talk track finalized & read-aloud tested; visuals built (SVG/Mermaid + click-through deck, recording-companion + standalone); record (Loom); accuracy pass on AI terms; distribute to pilot SEs; log feedback → refine.
7. **Open notes / flags** — note panel: draft decisions, metaphors to validate, accuracy/recency risks, length watch.

### Workflow (program-specific; general loop & mechanics are in the shared file)
**The whole curriculum is already tracked as Sub-tasks under <PROJECT>-<N> (in Backlog).** Do NOT create new work items for a nugget that already has one — find the existing subtask and move it through its lifecycle: **Backlog → In Progress (first action) → Review (when the draft package is done).**

**Step 0 — Claim the work item (FIRST action, before drafting).** Find the existing <PROJECT_KEY> sub-task:
```
twg jira workitem query --site hello --jql 'parent = <PROJECT>-<N> AND summary ~ "<nugget title>"' --agent-fields data.issues.key,data.issues.summary,data.issues.status.name
```
Transition it to **In Progress** immediately so the board reflects active work:
```
twg jira workitem update --site hello --id <KEY> --status "In Progress"
```
(Only if no subtask exists: create one under <PROJECT>-<N> `--type "Sub-task" --parent <PROJECT>-<N> --labels ai-backlog`, then proceed. Rare — the curriculum is pre-seeded.)

**A. Scope** — clarify Tier, the single concept, hook, ah-ha, prereqs, what it sets up. If accuracy-sensitive/fast-moving (Rovo product names, agent/skill definitions, Rovo Dev CLI → Rovo CLI rename, Alta), ground in the research report or a fresh internal search first, and add a "re-verify right before recording" flag.

**B. Draft + build visuals** — write the package in the structure above, in the author's voice, AND build the real visual assets (SVG/Mermaid + the click-through scene deck) per the shared Visual Asset Toolkit — recording companion + standalone self-serve. For designed illustration art beyond Rovo's direct output, write a spec for the Claude Code path. Working draft, not an outline. Present for review unless she says publish directly.

**C. Publish** as a **child of the planning doc**:
```
twg confluence page create --site hello \
  --space-id "~YOUR_PERSONAL_SPACE_KEY" \
  --parent-id <PLANNING_DOC_ID> \
  --title "Nugget <#> — <Title>" \
  --body-file <file>.html --body-format html -y
```

**D. Update the work item with assets (NOT create).** Update the existing subtask (from Step 0) — add links (Confluence page, click-through deck path, Loom when recorded, any visual-companion repo) + a short summary of what was built:
```
twg jira workitem update --site hello --id <KEY> --description-format markdown --description "<markdown with links + summary>"
```
Then transition it to **Review** when the draft package is complete:
```
twg jira workitem update --site hello --id <KEY> --status "Review"
```
(Jira description-format gotcha is in the shared file: `--description-format markdown` exists only on `update`, never use HTML.)

**E. Keep the build tracker in sync** — in the planning doc's build tracker, link the nugget name to its page and update the Status lozenge (Backlog → Draft → Recorded → Published).

### Program-specific guardrails (in addition to shared)
- **Accuracy is high-stakes** — this goes to the author's own team; a wrong claim on camera undercuts the program's "be precise" credibility.

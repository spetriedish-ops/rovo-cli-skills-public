# Rovo CLI Skills — public patterns

A small, public-safe subset of the Rovo CLI **skills** I build to work AI-natively as a
solutions engineer. Shared here as reusable *patterns* — how to structure a skill, capture a
voice, and turn AI work into engaging enablement — not as turnkey tools (internal IDs, account
data, and people are genericized to placeholders like `<PLANNING_DOC_ID>` / `[sponsor]`).

> Most of what I build with AI is internal and stays private. This repo is the part I can share.

## What's here

| Path | What it is |
|---|---|
| `skills/learning-distiller/` | Turn a single learning into one engaging, illustrated micro-nugget (not a wall of text). Includes the anti-"AI slop" philosophy and a code-based visual approach. |
| `skills/nugget-builder/` | Produce a progressive series of short Loom enablement "nuggets" — talk track + real visuals + a tracked Jira lifecycle. (Placeholders where internal context was removed.) |
| `skills/enterpriseclaw-build-guide/` | A hands-on build/troubleshooting guide skill. |
| `skills/demo-content-seeder/` | Seed a deliberately messy Confluence page into a demo site so you can clean it up live with AI in front of an audience. The interesting part is the **defect menu** — each planted flaw is chosen because a specific AI capability visibly fixes it, plus a mandatory "payoff defect" that makes the cleanup a business point rather than a cosmetic one. Includes a reset-master pattern for re-running the demo. |
| `skills/qtr-builder/` | Build a recurring Quarterly Technical Review (QTR) presentation — a *process-first* skill that drives the thinking (track, accounts, audience, goal), grounds it in real data, sequences plays into one narrative, sharpens closing questions, and produces a brief + optional interactive deck. Flexible across tracks/accounts/focus. Includes `assets/qtr-deck-shell.html` — a ready-to-fill, brand-styled interactive deck shell (blank, no customer data) + its `HANDOFF.md`. |
| `shared/enablement-shared.md` | The DRY pattern: common machinery (voice rules, anti-slop principle, a **Visual Asset Toolkit** for code-based diagrams + click-through decks) that multiple skills reference instead of duplicating. |
| `shared/VOICE.md` | A **voice-capture** file + redirect log — how I calibrate an AI to write in my voice over time via an edit-and-diff loop. |
| `shared/EXPERIMENT-LOG.md` | A log of a structured autonomy/voice/format experiment (delegating more to the agent, measuring edit-delta). |

## The ideas worth stealing

- **A skill is a reusable instruction set** with YAML frontmatter (`name`, `description`) so it's
  discoverable; the agent loads it on demand.
- **DRY across skills** — factor shared rules into one referenced file (`enablement-shared.md`)
  rather than copying them into every skill.
- **Voice capture by edit-and-diff** — let the human edit the AI's draft, diff it, and fold the
  patterns back into a voice file. Oversight shrinks as the profile sharpens.
- **Visuals as learning tools** — code-based SVG/Mermaid diagrams + a shared "deck engine" for
  click-through assets, so enablement is engaging instead of another ignored wiki page.
- **Anti-slop principle** — every asset must carry a point of view; comprehensive-but-voiceless
  is the thing to avoid.

## Note

These are genericized copies of skills that run from a local Rovo CLI setup. Replace the
`<PLACEHOLDER>` values with your own project/space/site to adapt them.

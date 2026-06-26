# Autonomy & Enablement Experiment — Log

> Purpose: a running record of the experiment in offloading more work to Rovo — turning the author's daily learnings into engaging, distillable enablement with less manual lift. Keeps "be bold and backtrack" from becoming "generate a lot and lose the thread." This log itself becomes a SAIL nugget + APEX story.

_Started: 2026-06-15_

---

## The three intertwined experiments

1. **Autonomy** — how much the author can offload (Level 1 plumbing → Level 2 draft-ahead → Level 3 run-a-loop).
2. **Voice capture** — can Rovo emulate the author's perspective well enough to avoid slop, with her in the loop *less* over time. (Tracked in `VOICE.md`.)
3. **Format** — moving beyond text into engaging artifacts (web pages, interactive/animated) that are *both* engaging *and* low-friction to distribute internally.

## Autonomy levels (definitions)

- **Level 1 — Batch the mechanics.** No approval needed for proven, reversible, personal-space actions (publish/update pages in the author's space, tracker updates, <PROJECT_KEY> subtasks in the established pattern, temp cleanup). the author gates anything leaving her orbit ([sponsor], team distribution, other spaces) + all content/strategy. **STATUS: ACTIVE as of 2026-06-15.**
- **Level 2 — Draft ahead.** Rovo autonomously produces complete, distill-ready assets end-to-end and queues them for batch review. Gated progression.
- **Level 3 — Run a loop.** Rovo works a backlog (draft → self-critique → revise → stage), the author reviews at milestones. Gated on Level 2 edit-delta dropping below "meaningful."

## Guardrails (constant)

- Nothing goes to [sponsor] or the team without the author's explicit greenlight.
- Voice/authorship stays in the loop for the foreseeable future — the author's perspective is the moat.
- Bold-then-backtrack is the point; capture learnings either way.

## Run log

> Format: date · level · what was attempted · the author's edit-delta / verdict · learnings.

- **2026-06-15** · Setup · Stood up `VOICE.md` + this log; confirmed Level 1 active; launched format probe (Learning Journal entry "Agent tool architecture: top-level vs MCP vs CLI" rendered in multiple formats). · **Verdict: positive.** the author: revising a proactively-created first take is *significantly* less cognitive load than creating from scratch; likes the approach a lot. · **Learning:** the core mechanism works — Rovo carries the blank-page burden, the author stays editor/taste. This is the green light to push toward Level 2. Format-specific verdicts (A/B/C) still pending detailed review.

- **2026-06-16** · Voice capture · Published Format A to personal Confluence; the author edited as editor-in-chief (opening paragraph only); Rovo diffed vs. stashed original and synthesized patterns into VOICE.md §7. · **Verdict: high-signal method.** the author's preferred workflow (she's a natural editor). · **Learning:** edit-diff > self-description for voice capture. Clear patterns: declarative-over-rhetorical, mental-model-first, precise adjectives, explicit reader benefit, steadier cadence. Validate across more samples before fully internalizing.

- **2026-06-16** · Level 2 (fully autonomous draft) · Rovo independently picked the entry ("Connected ≠ Allowed" / scoped OAuth), format (illustrated micro-nugget), angle, and voice; published HTML + editable Confluence versions. · **Verdict: success.** the author: "voice is much closer to something I would have written myself"; her edits shifted from voice-fixes to adding audience/domain perspective. Edit-delta on voice: small (4 light edits, 3 about audience navigation + 1 domain-expertise add). · **Learning:** the experiment has graduated — voice is largely captured; the durable, valuable gap is the author's audience judgment + domain expertise (what the reader fears/knows/will do). That gap should stay hers. Green light to lean on Level 2 for first drafts; consider gated Level 3 for lower-stakes pieces.

- **2026-06-16** · Level 3 (GATED autonomy) via new `learning-distiller` skill · Rovo independently picked the entry (grep/jq/pipes — chosen for the "remove CLI fear" goal + high illustratability), drafted, then **self-critiqued against VOICE.md and revised once before the author saw it**. Self-critique caught + fixed: a rhetorical opener (→ declarative), a clever panel label (→ "Key concept"), buried reassurance (→ front-loaded the "you don't memorize it" comfort), and a stylized idiom (→ "assembly line / Lego blocks", the familiar one). · Published HTML + editable Confluence; awaiting the author's red pen to measure residual edit-delta. · **Test question:** did self-critique-before-review shrink the author's edits further, and was the self-critique honest/useful (vs. rubber-stamping its own draft)?

## Metrics we care about

- **Edit-delta:** how much the author has to change a Level 2/3 draft (proxy for voice-capture quality).
- **Time-to-asset:** how long from "learning happened" to "shareable asset exists."
- **Consumption signal:** do teammates actually engage (vs. the ignored-Confluence-firehose baseline)?
- **Slop test:** would the author be comfortable putting her name on it as-is?

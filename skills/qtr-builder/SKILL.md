---
name: qtr-builder
description: Help the author build their Quarterly Technical Review (QTR) — a recurring per-SE presentation to the Solutions Engineering team. Drives the THINKING first (track, account(s), audience, the single teaching/ask goal), grounds it in real account data, structures to the QTR's segment flow, sequences plays/issues into a defensible narrated order, sharpens closing questions, then produces the artifact (a written brief + optional interactive deck). Flexible across QTR tracks, any accounts, and any focus area. Use when prepping a QTR, when one is coming up, or to reuse the QTR workflow. Afterward, log the outcome to memory + an activity/impact ledger.
---

# Skill: QTR Builder

Builds a **Quarterly Technical Review** — a recurring (~quarterly), per-SE presentation to the SE team,
presented one topic/account at a time to a fixed segment flow. (IDs, account names, and paths here are
genericized to placeholders — swap in your own.)

Built from one worked example: a two-account, expansion-focused, *teaching* QTR for a mostly-new-hire
team. That instance is the **worked example, NOT the template.** The durable value is the **process**;
the specific choices (which track, which accounts, which visual) change every quarter.

## The #1 rule: separate durable process from this-quarter's choices

Do NOT bake a past quarter's specifics into the plan. Each QTR re-decides:
- **Track** — pull the live options from your QTR overview page (e.g. Opportunity Overview,
  Roadblock/Rescue, Executive Access, Success Showcase, Miscellaneous). Don't assume last quarter's.
- **Account(s)** — could be totally different accounts than before.
- **Focus** — may not be "outline opportunities" at all (could be unblocking a stuck deal, cracking
  exec access, showcasing a win to replicate, etc.).
- **Audience goal** — teaching a new team vs. genuinely soliciting help vs. showcasing impact.
- **Visual approach** — reuse a prior deck pattern OR try something new. Never assume the deck.

If you find yourself copying a prior quarter's sequencing or visual into a new QTR without the author
choosing them, stop — that's over-fitting to the last example.

## Where things live (adapt to your setup)
- **QTR overview/template page:** `<QTR_OVERVIEW_PAGE>` — lists the tracks + segment flow + timings.
  Read it fresh each quarter; the format can change.
- **Artifacts:** build locally in your work dir. Written brief -> your personal Confluence space
  (`<PERSONAL_SPACE_KEY>`). **Never commit real customer data to a public repo.**
- **Outcome capture:** an activity/impact ledger (`<LEDGER_PATH>`), one-way sync to its page;
  durable account facts -> a local `reference/` dir.
- **Voice:** read your voice-capture file (`<VOICE_FILE>`) and apply it (esp. avoid the "not X, it's Y" tell).

---

## Workflow

### Step 1 — FRAME (highest-value step; do this before building anything)
Pull the current QTR overview page for the live track list + segment flow. Then lock, with the author:
- **Track** + **account(s)** + **audience** + **the single goal** (the one thing this QTR is really for).
- Surface the *governing constraint* of each account (e.g. budget alignment vs. product availability) —
  it shapes how everything sequences. This framing conversation is where the best thinking happens;
  don't rush to build. Present 2-3 framing options with tradeoffs when the choice isn't obvious.

### Step 2 — GROUND in real data
Pull live account context (CRM opps, account health, recent chat/docs/recordings). If a source is down
or returns nothing, flag it and use a placeholder — never invent financials, dates, or roadmap timing.
Mine existing local material too (pipeline docs, prior territory plans, research reports).

### Step 3 — STRUCTURE to the segment flow
Map content to the QTR's segments with their timings (read from the overview page — don't hardcode).
Let each segment's *content* flex to the track. Keep the timing honest for the slot you have.

### Step 4 — SEQUENCE & PACKAGE (the senior-SE skill being modeled)
Turn raw plays/issues/wins into a **defensible, narrated order**: what leads, what follows, and *why*.
Call out the packaging insight (many asks -> one narrative). If the audience is new, add "why I sequence
it this way" teaching callouts — that's the transferable content. Name what's credible vs. wishful.

### Step 5 — SHARPEN the closing questions
Draft thoughtful, audience-calibrated questions. Good questions signal humility AND that you've thought
through the nuances (leaders read question quality as a proxy for depth). Tie each to a real
risk/decision in the plan. For a new-hire audience, frame as "source proven plays from those who've
sold X," not "solve my problem." Offer alternatives; let the author pick the final set.

### Step 6 — BUILD the artifact
Default: a **written brief** (build-to-flow) as the working/reference doc. Then ask whether the author
wants an **interactive deck** as the presentation layer.
- If yes: reuse a prior deck pattern OR build a new one — the author's call each quarter (they may want
  a more ambitious visual if they have bandwidth). See "Reusable building blocks" below.
- Always match artifact TYPE to need (working doc vs. deck vs. slides). Draft, don't over-outline.

### Step 7 — CAPTURE (afterward)
After the QTR: log the outcome + corrected account facts to memory (`reference/`), and add a ledger
entry (contribution + impact, not activity; verified facts only). Pull the recording if shared, but
VERIFY extracted facts with the author — transcripts mishear names and numbers.

---

## Reusable building blocks (optional — reference, not required)
- **Interactive HTML deck shell (included):** `assets/qtr-deck-shell.html` is a ready-to-fill,
  self-contained single-file deck (blank placeholders, no customer data) built for a Team-branded QTR.
  `assets/HANDOFF.md` documents its structure and the enumerated data-injection points. To use it: copy
  the shell into your work dir, inject your content (data object + static text) via targeted find/replace,
  then verify + preview. Treat it as a *reference/starting point*, not a mandate — building a new, more
  ambitious visual next quarter is encouraged.
- **Workflow-selector "maturity journey"** — each opportunity = its own journey; stations = concrete
  sales steps; adaptive step count; done/holding step states for in-flight motions.
- **Closing-questions grid**, **base64-embedded logos** (portability), **account overview cards**.
- **Deck build discipline:** build locally (not a temp dir); inject via targeted find/replace; if the
  agent can't render HTML, verify structurally (`node --check` the script, grep for dangling refs /
  leftover placeholders / new content, serve + curl 200) and have the author do the visual eyeball.
- **Serve previews DETACHED** (`nohup python3 -m http.server <port> &`) so the server survives.

## Guardrails
- Draft-only for anything customer-facing; anonymize/validate before external use.
- Never invent financials, dates, or roadmap timing — flag gaps to fill.
- Never commit real customer data to a public repo; personal-space writes are pre-approved.
- Apply your voice file; self-audit for the "not X, it's Y" tell before publishing.

## The idea worth stealing
A recurring presentation is a *process*, not a template. Encode the **thinking** (frame -> ground ->
sequence -> question) as the durable spine, and keep the **content + visual** free to change every
cycle. The reusable win is the discipline of sequencing many asks into one narrative and grounding
every claim in verified data — with visible artifacts (a brief, a deck) at the end.

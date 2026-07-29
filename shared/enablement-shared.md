# Enablement — Shared Reference

Shared machinery for the author's enablement-content skills. Both **`nugget-builder`** (SE AI Upleveling Loom program) and **`learning-distiller`** (standalone illustrated micro-nuggets) reference this file so the common rules live in ONE place and don't drift. Read this alongside the calling skill.

> If this file's path can't be found (e.g., a different machine), ask the author where her `enablement-lab/` lives. Canonical path: `~/ai_work/enablement-lab/`.

---

## Calibration files (read before drafting, every run)
- **Voice profile (REQUIRED):** `~/ai_work/enablement-lab/VOICE.md` — the author's captured voice patterns + redirect log. **VOICE.md is the source of truth for voice.** Read it before drafting and apply the patterns.
- **Experiment log:** `~/ai_work/enablement-lab/EXPERIMENT-LOG.md` — append a dated entry after each substantive run.

## Source feedstock (where learnings come from)
- **Learning Journal:** Confluence page `<LEARNING_JOURNAL_ID>` (the author's personal space) — concepts she learned and wants to understand.
- **AI Diary:** Confluence page `<AI_DIARY_ID>` — morning brain dumps / reactions / strategic noticings.
- Both live in the author's personal space `~YOUR_PERSONAL_SPACE_KEY` on `YOUR_SITE.atlassian.net`.

---

## Anti-slop principle (the bar for everything)
The differentiator is NOT generation — it's **curation, voice, format, and audience-read**. The bar for every asset: *worth a busy teammate's time.* Beat the "endless AI-authored Confluence pages no one reads" status quo. If it's just text in a nice container, it's not done — graphics must **illustrate** the concept, not decorate it.

## Visual Asset Toolkit (shared — visuals are the anti-slop mechanism)
Real illustrations are what separate a worthwhile asset from text in a nice container. Both skills build actual visuals, not just descriptions of them. Rovo can produce these directly, no external tools:

- **SVG diagrams** — for concepts with structure: spectrums/scales, flows, before/after comparisons, wireframes, nested-box mental models, architecture. Hand-author the SVG; label clearly; use a consistent palette (accent `#5B5BD6`, success `#36b37e`, warn `#ff991f`).
- **Mermaid diagrams** — `flowchart`, `sequenceDiagram`, etc. Native in Confluence via `<pre><code class="language-mermaid">…</code></pre>`. Best when the relationship is a graph/flow and you want it to render + stay editable in Confluence.
- **Click-through HTML deck** — a browser-opened file with keyboard-advanced "scenes"/beats and SVG/animation inline. This is the hero interactive artifact.
- **Designed illustration art** (polished infographic aesthetic, generated imagery) — beyond what Rovo renders directly; **write a clear spec** and route to the Claude Code / image-model path. (Precedent: the 0a animated scene deck was built this way.)

**Each visual must teach** — show a relationship the words can't (a spectrum, a flow, a contrast). If a graphic only decorates, cut or redo it.

### Deck architecture — SHARED ENGINE is canonical (decided 2026-06-26)
All click-through decks use the **shared deck engine**, same DRY principle as these shared `.md` files: fix the engine once, every deck inherits it.
- **Location (single home):** `nugget-decks/` — `deck-engine.css` (theme/scenes/chrome) + `deck-engine.js` (navigation) + `index.html` (the hub that links every deck). One local server (`python3 -m http.server` from the workspace root) serves them all.
- **A deck file = content only:** `<section class="scene">` per beat, reveals via `[data-step="N"]`, links the two engine files, includes `<div id="dots"></div>` + `<div id="hint">` chrome. Put only deck-specific CSS (e.g., custom SVG label classes) in a small per-deck `<style>`. Palette tokens come from the engine (`--blue #4C9AFF`, `--green #57D9A3`, `--red #FF7452`, `--accent` etc.).
- **Controls (consistent everywhere):** → / click = next · ← = back · H = hide UI · F = fullscreen · 1-9 = jump to scene.
- **Always add the new deck to `nugget-decks/index.html`** (the hub) so it's discoverable.
- **Do NOT build new self-contained decks** — that pattern caused drift and was consolidated away on 2026-06-26.

**Export-to-self-contained (on demand only):** when the author needs a *portable single-file leave-behind* (email it, drop in Slack, open via `file://` with no server), inline the engine CSS/JS into one deck as a one-off export. Author in the shared engine; export only when portability is the explicit need.

**Two lifecycles for the same deck (build once, use twice):**
- **Recording companion** — for a Loom nugget, the click-through deck is what the author advances on screen while narrating, synced to the talk-track beats.
- **Standalone self-serve leave-behind** — the same deck (lightly captioned so it stands alone without narration) doubles as a click-through asset people can consume without the video. Build it so it works both ways.

## Voice patterns (current synthesis — VOICE.md is source of truth)
- **Lead with the mental model / lens** before the details.
- **Declarative, not rhetorical** — avoid "ever wondered…?" hooks; state the orienting idea plainly.
- **Precise over punchy** adjectives; steadier cadence; break up em-dash chains.
- **State the reader benefit early.**
- **Functional signposts over clever labels** ("Key Concept", "Takeaway for customer conversations" — not writerly flourishes).
- **Use the canonical idiom the audience already knows** (don't make them translate a stylized variant).
- **Leave room for the author's audience-specific framing** — she front-loads what the specific reader *fears/knows/will do* (e.g., a security buyer leads with "how do we stop it doing what it shouldn't," not "what can it do"). Invite this; don't fabricate it.
- **Tone:** conversational, warm, unhurried, direct. No corporate fluff, no performative enthusiasm.

## ⛔ HARD voice rule — avoid the "It's not X, it's Y" construction
The antithesis/negation-flip — **"It's not X, it's Y"**, and variants "not X but Y", "less X, more Y", "Not X. Y.", "This isn't about X, it's about Y" — is a top AI-writing tell that sensitized readers spot instantly. **Default to eliminating it:** state Y directly and let it stand, or show the shift with a concrete example. Narrow exception: correcting a genuine, specific factual misconception (not for manufactured punch) — flag it when used. **Self-audit every draft** for "isn't…it's" / "not…but" flips before publishing. (Also in global AGENTS.md.)

---

## The core loop (both skills share this)
1. **Pick / confirm the source learning.** If the author names one, use it. If running autonomously, pick the most *teachable* item (a framework / spectrum / counterintuitive take with a clear "so what" beats a one-off gotcha) and state your reasoning.
2. **Read VOICE.md;** apply patterns.
3. **Draft** a working draft (not an outline), in the author's voice, applying the anti-slop bar.
4. **(Optional gated self-critique)** Before showing the author: critique the draft against VOICE.md + the anti-slop bar, revise once, note what changed. Be honest, not self-flattering.
5. **Stash a pristine original** (`*-ORIGINAL-do-not-edit.html`) before the author edits, so the post-edit diff is clean.
6. **Publish** to the author's personal space (allowed without a second approval cycle). Title clearly.
7. **the author red-pens** the published page.
8. **Diff** her edit vs. the stashed original; **fold *voice* edits into VOICE.md** (new dated sample) and **log the run** in EXPERIMENT-LOG.md. Treat *audience/domain* edits as the durable human layer (the moat), not a defect to engineer away.

---

## Confluence / Jira mechanics (gotchas baked in)
- **Load the `confluence-content` skill** for rich HTML rules before any create/update.
- **CLI surface changed (>= 1.0.25):** the command is `twg confluence content ...` — `twg confluence page ...` no longer exists. The bundled `confluence-content` skill still documents the old surface; ignore it. Reads use `--detail full --format html`; writes use `--format html` (not `--body-format`).
- **Updates need an OCC snapshot token.** Get it from the preceding read, then pass it back:
  ```
  twg confluence content get <id> --detail full --format html --body-output-file p.html -o json   # read snapshotToken
  twg confluence content update <id> --body-file p.html --format html \
    --snapshot-token "<token>" --version-message "..." -y
  ```
- **Images CAN be uploaded and embedded programmatically** (previously believed impossible). Three steps:
  1. `twg confluence content attachments upload <pageId> --file <path> [--comment "..."]`
  2. `twg confluence content attachments list <pageId> -o json` — read each `fileId`
  3. Embed in the body HTML with the media node, where collection is `contentId-<pageId>`:
     ```html
     <figure data-type="media-single" data-layout="center" data-width="90">
       <div data-type="media" data-media-type="file" data-id="<fileId>"
            data-collection="contentId-<pageId>">name.png</div>
     </figure>
     ```
  Verify by re-reading the page and confirming the media nodes survived the round-trip. This means screenshots/diagrams no longer need manual drag-and-drop.
- **Always fetch fresh HTML** before editing; make minimal changes; never overwrite from memory.
- Use a meaningful `--version-message` on every update.
- **Personal space key:** `~YOUR_PERSONAL_SPACE_KEY` on `YOUR_SITE.atlassian.net`.
- **Temp files:** name them `tmp_rovo_*` and delete them when done.
- **Mermaid:** `<pre><code class="language-mermaid">…</code></pre>` (renders natively in Confluence).
- **Jira descriptions are ADF, NOT HTML.** On `twg jira workitem update`, pass `--description-format markdown` (markdown bullets/headings/links, not HTML tags — raw HTML renders as literal text) and address the issue with `--id <KEY>` (not `--key`). NOTE: `--description-format` exists only on `update`; `workitem create` auto-detects format from `--description`, so pass plain markdown.

## Shared guardrails
- **Accuracy is high-stakes** (team- and customer-facing). Verify technical claims; flag anything uncertain or fast-moving for the author to re-verify.
- Use the verified internal vocabulary (**Noun Library:** Agent, Tools, Skills, Subagents, MCP; deprecated: Atomic skills→Tools, Agentic skills→Skills, Scenarios→Subagents).
- **"Harness" is a technical term, not shipped product branding** — use it to explain mechanics, not as Atlassian marketing.
- **Protect embedded Rovo's credibility** — it's a product Atlassian sells. Frame it as the on-ramp / right tool for in-context moments, not "training wheels." The defensible motivational claim is "you can't get the same *results* in embedded."
- **Drafts before publishing** anywhere beyond the author's personal space; personal-space pages may be published directly when she's asked.
- **Don't commit the author to follow-ups or obligations** inside any asset without asking.
- Never present content as an official Atlassian position.

---

## Which skill am I in? (sibling map)
- **`nugget-builder`** = episodes of the **SE AI Upleveling program**. Output: a **Loom video** package (talk track + visual map + production checklist). Program-bound: tiers, the planning-doc parent, <PROJECT_KEY> Jira tracking, a build tracker. Heavyweight, sequenced.
- **`learning-distiller`** = **one learning → one standalone illustrated asset**. Output: a self-contained illustrated **page** (HTML + editable Confluence) with code-based diagrams. Topic-agnostic, run anytime, no program ceremony, no Jira tracking by default.
- **One line:** nugget-builder makes *episodes of a show*; learning-distiller makes *standalone illustrated explainers*. A learning-distiller asset can graduate into a nugget-builder episode if it belongs in the curriculum.

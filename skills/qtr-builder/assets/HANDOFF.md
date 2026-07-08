# HANDOFF — FY27 QTR Presentation Page

**Audience for this document:** an AI coding agent (Rovo CLI) working on Sarah Petrie's work laptop.
**Your job:** take `qtr-team26.html` (a finished, verified presentation shell containing only placeholder data) and inject the real account data for Sarah's Quarterly Technical Review. The design, branding, structure, and interactions are done — do not redesign them. Everything you need to change is enumerated below.

---

## 1. What this is

A single self-contained HTML page (no build step, no external requests) that serves as the presentation for Sarah's FY27 QTR. It deliberately imitates the visual identity of **Atlassian Team '26** (Anaheim, May 2026) — colors, type, and motifs were extracted from the live event page CSS, so treat them as brand-accurate and do not change them.

The page flow:

1. **Dark hero** — RKO theme tagline: "This is the year we become unstoppable."
2. **Yellow marquee strip** — section ticker.
3. **Section 01: Account One deep dive** (blue accent) — overview card, challenges, opportunities.
4. **Section 02: Account Two deep dive** (purple accent) — same structure.
5. **Section 03: The maturity journey** — the interactive centerpiece. A winding SVG road with five stage stations (Discover → Align → Prove → Adopt → Scale). Opportunity dots sit on the road at their current stage. An account toggle recolors the road (blue/purple) and swaps the dots. Clicking a station shows stage details + which opportunities are at that stop.
6. **Section 04: The FY27 plan** — quarter-by-quarter milestones (blue dots = Account One, purple = Account Two).
7. **Closing CTA + footer.**

Context that must survive your edits:

- Sarah has **more than two accounts**. These are only the two in focus for this QTR. Never write copy implying her whole patch is two accounts.
- The FY27 revenue kickoff theme is **"Unstoppable"** — keep the tagline and its echoes (hero, marquee, closing).
- The placeholder version of this page also exists as a Claude artifact at `https://claude.ai/code/artifact/79b3f581-5afe-438a-b8ca-804135e90f9d` (reference only; you deploy the real-data version wherever Sarah directs).

## 2. File inventory

| File | Role |
|---|---|
| `qtr-fy27/qtr-team26.html` | The entire page — markup, CSS, JS, data. The only file you edit. |
| `qtr-fy27/HANDOFF.md` | This document. |

## 3. Where the data lives — your edit points

### 3a. The `DATA` and `STAGES` objects (JS, bottom of the file)

Marked with `/* ===== DATA — REPLACE ON WORK LAPTOP ===== */`. This drives the opportunity cards, the journey dots, the stage detail panel, and the account toggle labels.

```js
DATA = {
  a: { label, color: "#1868DB", opps: [{ id, title, desc, value, stage }] },  // Account One (blue)
  b: { label, color: "#964AC0", opps: [{ id, title, desc, value, stage }] },  // Account Two (purple)
}
```

Rules the rendering code depends on — breaking these breaks the page:

- **Keep the keys `a` and `b`** and keep the two colors as-is (they match the CSS accent system).
- `label` → real account name. Feeds the toggle buttons, detail panel, and opp-card grouping. Keep it short (fits in a pill button).
- `id` must stay in the pattern `"X-n"` (e.g. `"MER-1"`): the number badge on each card renders `id.split("-")[1]`, and the journey dot renders the same digit. One hyphen, digit(s) after it.
- `title`: the journey-dot tooltip shows `title.split("—")[0]` — the text **before an em dash (—)**. So write titles as `"Short name — longer qualifier"`. A title without an em dash also works (whole title becomes the tooltip).
- `stage` is an integer 1–5 (1 Discover, 2 Align, 3 Prove, 4 Adopt, 5 Scale) — the opportunity's **current** maturity.
- Opportunity count per account is flexible. Three per account is the designed density; more than five will crowd the road (dots stagger backwards from their stage station).
- `STAGES` array: the five stage definitions (name, target quarter `q`, description `what`, `exit` criteria). Refine wording to Sarah's actual maturity language if she has one, but keep exactly five stages and keep the fields.

### 3b. Static placeholder HTML (search for the word `placeholder`)

Every remaining placeholder is in the markup. Grep the file for `placeholder` — each hit is an edit point:

- **Hero meta**: presenter name, review date, and the scope line ("2 accounts in focus · 6 opps") — update counts to match reality.
- **Both account overview cards** (`<article class="account-card ...>`): name, `Industry · Segment · Region` line, background paragraph, and the three stat tiles (`Seats / users`, `ARR`, `Health score` — the `<b>—</b>` dashes take real values; labels can change).
- **Product footprint tiles**: inline SVGs approximating Jira / Confluence / Rovo / JSM / Loom glyphs, plus a `+N` overflow tile. Adjust the `title` attributes and `+N` to the real footprint. All tiles use brand blue `#1868DB` per Atlassian's post-2025 logo system (glyph varies, color doesn't) — keep that.
- **Challenge cards** (`<article class="challenge">`, two per account): headline, two-sentence description, and severity chip — `<span class="chip high">High</span>` or `chip med` / `Medium`. To add a third challenge, duplicate an `<article class="challenge reveal">` block inside the same `challenge-grid`.
- **Quarter milestone lists** (section `#plan`): each `q-item` is one milestone; the dot class is the account color (`d-blue` / `d-purple`). Month ranges in the `q-head` spans assume an Aug-start fiscal year — correct them if wrong.
- **Account names appear as static text** in: nav links, both section-head `<h2>`s, the plan legend, and the marquee strip. The JS only updates the journey toggle buttons from `DATA` — update the rest by hand (search for `Account One` and `Account Two`).

### 3c. Hero and closing copy

Currently themed around "Unstoppable" with generic scope copy. Personalize numbers ("Six opportunities", "2 accounts in focus · 6 opps") if counts change, but keep the tagline.

## 4. Constraints — do not violate

1. **Self-contained file.** No CDN scripts, no external fonts, no fetch calls. If deployed as a Claude artifact, a strict CSP blocks all external requests silently.
2. **Fonts:** the stacks start with `"Charlie Display"` / `"Charlie Text"` (Atlassian's licensed faces). They resolve only if installed on the presenting machine; the system-font fallbacks are tuned to look right without them. Don't replace the stacks.
3. **Both themes are designed.** All colors flow through CSS custom properties on `:root`, with dark overrides in `@media (prefers-color-scheme: dark)` **and** `:root[data-theme="dark"]` / `:root[data-theme="light"]` blocks. If you add any colored element, use the existing tokens; if you add a new token, define it in all four places.
4. **The brand system is intentional.** `#1868DB` blue, `#101214` ink, `#FFC716` yellow accents, `#964AC0` purple, asymmetric blob radii (`48px 24px 48px 24px`), pill CTAs with hard yellow offset shadows — verified against Atlassian's live Team '26 CSS. Don't "improve" them.
5. **Real data stays on the work laptop.** This repo copy is placeholder-only by design (it was authored on Sarah's personal machine, and the repo lives under her personal GitHub account). Do not commit real customer names, ARR, or health scores back to this repo — deploy the filled-in version through work channels only.
6. `preserveAspectRatio="none"` on the road SVG plus JS `getPointAtLength` positioning means the road and its nodes scale together — don't change the SVG `viewBox` (0 0 1160 480) or the `STAGE_T` fractions without re-testing dot placement.

## 5. How to verify after editing

1. Serve locally (any static server): `python3 -m http.server 8642 --directory qtr-fy27` → `http://localhost:8642/qtr-team26.html`.
2. Console must be clean (a data typo usually throws in `renderOppCards` or `placeTravelers`).
3. Check: hero tagline renders; each account chapter shows its real overview/challenges/opportunities; opportunity count per grid matches `DATA`.
4. Journey: toggle both accounts (road recolors blue ↔ purple, dots move), click all five stations (detail panel updates, opportunities listed at the right stops), click an opportunity card (page scrolls to journey with that account + stage active).
5. Check both light and dark themes (`prefers-color-scheme`).
6. Resize to ~900px — chapters stack to one column; the journey canvas scrolls horizontally inside its container (page body must never scroll sideways).

## 6. Known trade-offs (intentional, not bugs)

- Challenges are static HTML while opportunities are data-driven — challenges have no interactive behavior, so markup was simpler. Move them into `DATA` only if Sarah asks.
- The journey shows one account at a time (by design — Sarah presents one account at a time); there is no "both accounts" overlay.
- Scroll-reveal animations (`.reveal` → `.in` via IntersectionObserver) are disabled under `prefers-reduced-motion`.

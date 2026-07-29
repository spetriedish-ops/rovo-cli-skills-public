---
name: demo-content-seeder
description: Seed deliberately flawed "before state" content into an Atlassian demo site so the author can clean it up live with AI in front of an audience. Builds a realistically messy Confluence page grounded in the demo site's own fiction, plants specific defects that each showcase a specific AI capability, and creates a reset master so the demo can be re-run. Use when the author needs a messy/bad/unstructured demo page, is prepping a live AI cleanup or "watch the AI fix this" moment, or asks to seed demo content in a demo site.
---

# Skill: Demo Content Seeder

Builds the **"before" half of a live AI cleanup demo**: a Confluence page that is convincingly bad, in ways that are *specifically* fixable by the AI capabilities the author wants to show.

The output is not "a messy page." It's a **staged set of defects**, each chosen because an AI move visibly fixes it, plus at least one defect whose fix delivers a business point rather than a cosmetic one.

Written for Rovo in Confluence, but the method is tool-agnostic — any AI editing surface works.

## ⛔ Never hardcode the site

Demo sites change constantly. **Never** bake a site prefix, space key, space ID, or parent ID into this skill or into a reusable template. Resolve all four at run time, every run (Step 0). If you catch yourself reusing IDs from a previous run, stop.

---

## Step 0 — Resolve the target (always)

Ask for the destination URL if it wasn't given. From it:

- `/wiki/spaces/<SPACEKEY>/...` → space key
- `/pages/<id>/` or `/folder/<id>/` → parent ID (pages can be parented to a **folder**)

Then resolve the rest:

```bash
twg access --by-site                                       # confirm the site prefix exists
twg confluence space get --key <SPACEKEY> --site <site>    # → numeric space ID (needed for create)
twg confluence tree --site <site> --target <PARENT_ID> --depth 2   # see what's already there
```

Restate site / space / parent / title back to the author before creating.

## Step 1 — Harvest the fiction (do not skip)

**This is the single biggest quality lever.** A messy page about generic "Project Alpha" reads as synthetic and the demo dies. A messy page about the demo site's *actual* fictional program lands.

Read 1–3 neighbouring pages in the space (PRD, program page, space home) and harvest:

- Program / project name and how people abbreviate it
- Company names, including any acquisition or merger backstory
- Systems and acronyms (the legacy on-prem thing is usually the richest source of mess)
- Jira project key, so referenced tickets look native
- 3–5 persona names to use as owners

```bash
twg confluence content get <id> --site <site> --detail full --format markdown
```

If the space is empty, ask for the fiction rather than inventing one — the seeded page has to match whatever else will be on screen.

## Step 2 — Pick the defects

Choose **8–12** from the menu. Every one must map to a capability the author intends to demo; drop any that don't.

| Defect to plant | What it sets up |
|---|---|
| No summary or context at the top | Summarize / generate a TL;DR panel |
| Long stream-of-consciousness prose blocks | Improve writing / make shorter |
| Heading levels out of order (h4 before h2), vague headings | Restructure, add real hierarchy |
| A "table" faked as a bullet list with pipe characters | **Turn into a table** — biggest visual win |
| Action items buried in prose, no owners or dates | Convert to action items / task list |
| Contradictory facts stated in two places (dates, targets) | AI surfaces the conflict a human skimmed past |
| A section duplicated verbatim further down | De-dupe |
| Raw pasted chat transcript with timestamps | Extract the decision, drop the noise |
| Inconsistent naming for the same thing (4+ variants) | Consistency pass |
| Undersized/oversized detail dumped in a paragraph (config, env) | Extract to table or code block |
| Vague lowercase title | Retitle — cheap, immediate |
| Ends mid-sentence | Gets a laugh, costs nothing |

**Two mandatory picks:**

1. **The payoff defect.** Bury something genuinely important — a hard blocker, a long-lead-time dependency, a real risk — inside the middle of a paragraph. When the restructure surfaces it as a flagged risk, the author gets to make the actual point: *the cleanup changed what leadership can see.* Without this the demo is cosmetic.
2. **The contradiction.** Two conflicting facts the audience can verify with their own eyes.

## Step 3 — Write it

Calibration rules, learned the hard way:

- **700–900 words.** Long enough to feel like a real neglected doc; short enough that a live cleanup finishes before the room drifts.
- **Messy content, valid HTML.** Broken markup fails the publish; it doesn't make the demo better.
- **Plausibly bad, not comically bad.** Every defect should be one a real engineer would actually produce under time pressure. Slapstick reads as fake and the audience disengages.
- **Sound like a tired human.** "i'll clean this up later", lowercase starts, "???", "TBD", "ask <persona> when she's back", "(i think i pasted this twice, leaving it)". These parenthetical asides are what sell it.
- **No AI tells.** No tidy parallel structure, no "It's not X, it's Y", no balanced tricolons. The whole point is that it reads unedited.
- **Title is a defect too.** Lowercase, vague, with "(WIP)" or "notes" in it.

## Step 4 — Publish + reset master

```bash
# 1. the demo page
twg confluence content create --site <site> --space-id <SPACE_ID> --parent-id <PARENT_ID> \
  --content-type page --title "<messy title>" --body-file ./tmp_<slug>.html --format html -y

# 2. pull the published HTML back down (this file is the reset source — keep it)
twg confluence content get <NEW_ID> --site <site> --detail full --format html \
  --body-output-file ./tmp_<slug>-master.html

# 3. the reset master page
twg confluence content create --site <site> --space-id <SPACE_ID> --parent-id <PARENT_ID> \
  --content-type page --title "ZZ RESET MASTER - do not edit - <short title>" \
  --body-file ./tmp_<slug>-master.html --format html -y
```

`ZZ` prefix so it sorts to the bottom and is obviously not the demo artifact if it appears on screen.

**Keep the local HTML file** for the duration of the demo work — it makes reset one command.

## Step 5 — Hand back

Give the author:

- Both URLs, labelled (demo page / reset master)
- **The defect table** — what was planted and which AI move each one sets up. They present from this.
- A callout of the payoff defect, so they know where the money moment is
- **A sensitivity flag.** Some realistic defects are awkward on an audience's screen — credentials committed to a repo, security lapses, named-person blame, anything resembling the audience's own known problems. Flag them and offer to pull. The author decides.

---

## Resetting between runs

Update in place (**default** — the URL stays stable, which matters mid-demo):

```bash
TOKEN=$(twg confluence content get <PAGE_ID> --site <site> --detail full --format html -o json \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['data']['snapshotToken'])")

twg confluence content update <PAGE_ID> --site <site> --snapshot-token "$TOKEN" \
  --body-file ./tmp_<slug>-master.html --format html \
  --version-message "reset to seeded state" -y
```

Version history accumulates across resets. Irrelevant for a live demo; if the session is being recorded and page history might get opened, delete and recreate instead for clean history — but note the page ID and URL change.

## Guardrails

- **Demo sites only.** Never seed deliberately bad content into a real internal space, a customer's instance, or anywhere it could be mistaken for genuine documentation. Confirm the target is a demo site before creating.
- Fictional data only. No real customer names, real deal data, real people outside the demo personas, or anything resembling real credentials — even as a planted "defect", use an obviously fake value.

## Verified command notes

- This CLI uses `twg confluence content <get|create|update>`; some bundled docs reference `twg confluence page ...`, which may not exist in your build — check with `--help`.
- `create` needs the **numeric** `--space-id`, not the space key.
- `update` requires `--snapshot-token` from a prior `get`/`create`; it lives at `data.snapshotToken` in `-o json` output.
- Pages can be parented to a folder ID via `--parent-id`.

## Extending

Same pattern works for other "before state" demos — a chaotic Jira backlog, an unstructured service-desk queue, a bloated meeting-notes page. The method transfers: harvest the fiction, plant defects that map to capabilities, always include a payoff defect, always build a reset master.

# Farming_Automation — Reference

## Status: PARKED (re-affirmed 2026-11-05)

A **piece of research, not an automation.** 33 tracked files: 30 markdown, 2 JSON, one
PDF, and **zero executable files** of any kind. The PDF is ~83% of the bytes.

Parked rather than retired because the research is real, sourced, and does not rot; parked
rather than revived because what it specifies is *physical*. Reasoning in `TODO.md`.

**Restart condition:** you own a tomato bed and a soil-water-tension sensor, and have
planted a row. That is the only gate. Nothing else here needs more thought first.

## What happened

An automated daily research agent ran 2026-06-04 → 2026-06-16 and converged a vague
question into a nearly-complete beginner irrigation prototype, one decision per day. It
has not run since; the last commit of any kind was 2026-10-09.

It did **not** stop at a clean finish — earlier versions of this file wrongly said "every
number chosen." `research_reports/last_run.json:14` names an exact next step that was
never taken (define the daily log schema), and
`wiki/pages/first-logging-boundary-...:47-49` lists four open sub-decisions. The research
stopped mid-stride. See `TODO.md` item 3.

`main_question.md` holds two original questions. **AI plant intelligence** (diagnose a
plant from images + species + soil + climate) was explored only at the dataset level and
is a dead branch — no wiki page pursues it. **Farm automation** is what all ten pages
build. `light_pest_control/`, added 2026-09-21, is an unrelated third question (lethal
blue-light insect control): a good 59-line question list, one PDF, zero wiki pages.
`TODO.md` item 4 recommends splitting it out.

## The prototype the research settled on

One outdoor tomato bed, drip-irrigated, one yes/no watering decision per day:

- 30 in raised bed, one trellised row, plants 18–24 in apart, beds on 4 ft centers
- 5/8 in drip tape, 12 in emitter spacing, ~0.45 gpm/100 ft, 10 mil wall, ~2 in off the
  plant line
- One soil-water-tension sensor at 6 in depth, read once daily at a fixed time
- Irrigate at 25–30 cb; run 110 minutes
- Skip and recheck if ≥0.25 in rain forecast within 24 h
- Recheck next day, never off the immediate post-run reading
- Log: daily reading, each runtime event, rainfall, rain-delay flag (fields undefined)

Soil context is loam / silt loam, bare ground or permeable mulch. Sources are US extension
services (Penn State, Oregon State, Utah State, USDA ARS, FAO) plus Toro drip-tape
literature; every page separates confirmed facts from inference.

## Layout

| Path | Contents |
|---|---|
| `wiki/pages/` | 10 sourced decision pages — the real substance |
| `wiki/INDEX.md` | Page index; all 10 links resolve |
| `research_reports/` | Last run (2026-06-16) and dated logs from 2026-06-04 |
| `light_pest_control/` | Separate question, no pages, 996 KB PDF |
| `TODO.md` | Ranked next steps |

## How to run it

You can't, and under PARK that is the expected state. `TODO.md` item 5 describes the only
software worth writing before hardware exists, and it is blocked on items 1 and 3.

## Known defects

- **The spec can over-water 2.2x.** The 110-min runtime assumes 3 events/week
  (`first-runtime-rule-...:26`), but `first-recheck-rule-...:27,29` permits a run every
  24 h — up to 2.21 in/week against a 1 in/week target. No page sets a minimum
  inter-event interval. `TODO.md` item 1 — a 15-minute fix the sources already imply.
- **No log schema.** The logging page says what to record (`:26-29`) but never the field
  list or file format (`:47`). `TODO.md` item 3.
- Two different `last_run.json` files exist (repo root = review record;
  `research_reports/` = research-agent record). Different schemas, same name.

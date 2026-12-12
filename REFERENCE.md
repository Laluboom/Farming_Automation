# Farming_Automation — Reference

## Status: PARKED (re-affirmed 2026-12-12, third time)

A **piece of research, not an automation.** 33 tracked files: 30 markdown, 2 JSON, one PDF,
**zero executable files**. The PDF is ~83% of the bytes. Parked rather than retired because
the research is real and sourced; parked rather than revived because what it specifies is
*physical*. Reasoning in `TODO.md`.

**Restart condition:** you own a tomato bed and a soil-water-tension sensor, and have
planted a row. That is the only gate. It is December and planting is ~May, so `next_review`
is set to **2027-04-06**, not the routine's usual ten days — see `TODO.md`.

## What happened

An automated research agent ran 2026-06-04 → 2026-06-16 and converged a vague question into
a near-complete beginner irrigation prototype, one decision per day. It has not run since;
every commit after it is the daily-review loop and its doer, most recently `8a101e6`
(2026-11-05), which added the 48-hour inter-event floor.

`main_question.md` holds two original questions. **AI plant intelligence** was explored only
at the dataset level and is a dead branch — no wiki page pursues it. **Farm automation** is
what all ten pages build. `light_pest_control/` is an unrelated third question (lethal
blue-light insect control): a good 59-line question list, one PDF, zero pages. `TODO.md` 5.

## The prototype the research settled on

One outdoor tomato bed, drip-irrigated, one yes/no watering decision per day:

- Raised bed ~30 in wide, one trellised row, plants 18–24 in apart, beds on 4 ft centers
- 5/8 in drip tape (Toro Aqua-Traxx or equiv.), 12 in emitter spacing, ~0.45 gpm/100 ft,
  10 mil wall, ~2 in off the plant line
- One tension sensor at 6 in depth, read once daily at a fixed time; a second at 18–24 in is
  explicitly a later upgrade, not version one
- Irrigate at 25–30 cb; run 110 minutes; skip if ≥0.25 in rain forecast within 24 h
- Recheck next day, never off the post-run reading, never sooner than 48 h after the last run
- Budget: 1 in/week, 348 min of drip time per inch, ~3 events/week
- Log: daily reading, each runtime event, rainfall, rain-delay flag — **fields undefined**

Soil is loam / silt loam. Surface condition is "bare ground or water-permeable mulch" — two
options, not one; see below. Sources are US extension services (Penn State, Oregon State,
Utah State, USDA ARS, FAO) plus Toro drip-tape literature; every page separates confirmed
facts from inference.

## Layout, and how to run it

`wiki/pages/` holds the 10 sourced decision pages — the real substance; all 10 `INDEX.md`
links resolve. `research_reports/` holds the agent's last run (2026-06-16) and dated logs
from 2026-06-04. `light_pest_control/` is the separate question: no pages, 996 KB PDF.
`TODO.md` is the ranked next steps. You cannot run any of it — there is no code, and none
worth writing until hardware exists.

## Known defects

- **The repo looks far less finished than it is.** Nine pages carry a
  `## What Still Needs To Be Chosen` section; **27 of their 36 bullets are already answered
  elsewhere in the repo**, and the 9 live ones collapse to two questions. This is the whole
  re-entry cost. `TODO.md` 1 and 3.
- **The mulch choice is both decided and not decided.** `first-threshold-...:29` fixes "bare
  ground or water-permeable mulch"; line 52 of the same file still lists it as open. It
  matters: `:22` records that under plastic mulch the 0.25 in rain-delay rule is *invalid*,
  not just mistuned. `TODO.md` 2.
- **No log schema.** The logging page says what to record (`:26-29`), never the field list
  or file format (`:47`). `TODO.md` 4.
- Two different `last_run.json` files (repo root = review record; `research_reports/` =
  research-agent record). Different schemas, same name.

Fixed, no longer listed: the 2.2x over-watering defect (no minimum inter-event interval) was
closed by `8a101e6` — `first-recheck-rule-...:30` sets the 48 h floor.

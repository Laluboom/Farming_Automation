# TODO — Farming_Automation

Verdict from the 2026-11-05 review: **PARK**, unchanged and for the same reason. The
research is real and sourced; what it specifies is *physical* — a raised bed, drip tape, a
tension sensor in the ground — and none of that exists. Until it does there is no
automation to write.

**What would have to be true to restart:** you own a tomato bed and a soil-water-tension
sensor (Watermark + reader, or a tensiometer) and have planted a row. That is the only
gate. The research does not rot in the meantime; Penn State and Utah State agronomy will
say the same thing next season.

## What this review changed, and why

Two cycles of evidence now say the same thing: **only ~15-minute markdown tasks ever get
done here.**

- 2026-09-23 review: task 1 was "write the first code" — untouched. Its two 15-minute doc
  chores both shipped within hours (`4c6af52`, `1f2ba6a`).
- 2026-10-09 review: task 1 was the frequency defect below — untouched. Its 15-minute
  `INDEX.md` fix shipped the same morning (`2a504b6`, 07:55).
- Nothing has been committed since 2026-10-09. The review itself ran 17 days late.

So the frequency defect has now been ranked #1 twice and skipped twice. The problem was
the framing: it was written as "research and author a new sourced wiki page choosing
between three options," which is an hour of real thinking. It does not need to be. The
answer is already sitting in the two pages — see item 1. It is now the quick win, because
that is the only size of task this repo actually completes.

---

## 1. `[QUICK WIN ~15min]` Cap irrigation frequency — the sources already decided it for you

**The defect (verified this review).** The 110-minute runtime was derived assuming exactly
3 events per week: `wiki/pages/first-runtime-rule-for-outdoor-tomato-drip-irrigation.md:26`
splits the weekly total "across about 3 irrigation events per week, spaced roughly every 2
to 3 days." The 1-inch weekly target only holds at that frequency.

Nothing enforces it, and the recheck rule contradicts it.
`wiki/pages/first-recheck-rule-after-a-tomato-drip-irrigation-event.md:27` rechecks the
next day, and `:29` permits a full run then if the sensor has dried to 25–30 cb. On a
30-inch bed in hot weather that is plausible daily.

Using the page's own Penn State figure — 348 min of drip time per inch
(`first-runtime-rule-...:25`) — each 110-min event applies **0.316 in**:

| Events/week | Water applied | vs. 1 in/week target |
|---|---|---|
| 3 (as derived) | 0.95 in | on target |
| 5 | 1.58 in | 1.6x |
| 7 (what the rules allow) | **2.21 in** | **2.2x** |

**Why this is 15 minutes and not an hour.** You do not have to *decide* the interval —
both pages already point at the same number:

- `first-runtime-rule-...:26` — events "spaced roughly every 2 to 3 days"
- `first-recheck-rule-...:40` — soils need "about 1 to 2 days to drain back toward field
  capacity"

The intersection is **≥48 hours**. Writing that down is *reconciling two existing sourced
figures*, not inventing a new constant. No new research, no new page required.

The edit: add a minimum-48-hour inter-event interval as a bullet in the First Prototype
Rule block at `first-recheck-rule-...:26-29`, and a one-line back-reference at
`first-runtime-rule-...:26` noting the interval is what protects its 3-events/week
assumption. A 48 h floor caps the week at ~3.5 events ≈ 1.11 in — within sight of target.

**Why it matters:** it is the only substantive defect left in the research, it is the thing
blocking item 5, and it is much cheaper to fix now than to rediscover from dead tomatoes.

---

## 2. [DOCS] Write `PROTOTYPE_SPEC.md` — the page that makes a future pickup cheap

Carried, and *more* right under PARK: if this sits a season, what decides whether it gets
picked up is whether you can re-enter it in five minutes instead of re-reading 640 lines
across ten files.

Every number is settled, just smeared out. All line cites below re-verified this review:

- bed 30 in raised, one trellised row, plants 18–24 in apart, beds on 4-ft centers, tape
  ~2 in off the plant line (`canonical-bed-layout-...:28,30,31,33`)
- 5/8 in drip tape, 12 in emitter spacing, ~0.45 gpm/100 ft
  (`first-drip-tape-specification-...:28,29,30`), 10 mil wall
  (`first-wall-thickness-...:26`)
- one tension sensor at 6 in (`first-sensor-depth-...:29`)
- irrigate at 25–30 cb (`first-threshold-...:30`) for 110 min (`first-runtime-rule-...:27`)
- skip if ≥0.25 in rain forecast within 24 h (`first-threshold-...:31`)
- recheck next day at a fixed time, never off the post-run reading
  (`first-recheck-rule-...:26,27`)
- log daily reading, each runtime event, rainfall, rain-delay flag
  (`first-logging-boundary-...:26-29`)

Split it into **"what to buy"** and **"the control rules."** The buy list *is* the gate on
this project — make it a shopping list you could act on in one trip. Fold in whatever
item 1 settles about frequency.

Keep the ten pages as the sourced derivations; this is an index, not a replacement.

---

## 3. [DESIGN] Define the daily log schema — the research's own un-taken next step

**New this review.** `REFERENCE.md` has been claiming the research "stopped with every
number chosen." That is not true, and it hid a real loose end.

`research_reports/last_run.json:14` records the agent's own exact next baby step, never
taken: *"Define the smallest concrete daily log schema for version one, including field
names for sensor reading, irrigation runtime, rainfall, and rain-delay status."*
`wiki/pages/first-logging-boundary-for-beginner-tomato-irrigation-prototype.md:47` lists
"One exact field list and file format for the daily log" as still open. The logging page
decided *what* to record (`:26-29`) but never *in what columns*.

So the research stopped mid-stride on its eleventh decision, not at a clean finish.

Scope: one short wiki page in the house format fixing a CSV header — date, tension_cb,
rain_in, rain_source, irrigated, runtime_min, delay_flag or similar — plus the two open
sub-decisions at `first-logging-boundary-...:48-49`: whether the rain field stores measured
or forecast rainfall (or both), and whether runtime is also converted to applied inches.

**Why it matters:** item 5's replay harness eats a `season.csv`, and nothing in the repo
says what its columns are. Without this, item 5 is blocked on *two* undefined things, not
one. Settling it is also the cheapest way to finish the research thread honestly rather
than leaving it dangling.

---

## 4. [DESIGN] Split `light_pest_control/` out — carried twice, now just decide it

Carried from 2026-09-23 and 2026-10-09, untouched both times. It is 59 lines of genuinely
good sub-questions (`light_pest_control/main_question.md`), a 996 KB source PDF (Hori et
al. on lethal short-wavelength light), and a wiki whose `INDEX.md` now correctly says it
has no pages. That PDF is ~83% of the repo's bytes.

Previous reviews offered two options and got neither. **The recommendation is: split it
into its own `04_early_stage_and_ideas` repo.** The reasons:

- Zero overlap with tomato drip scheduling beyond the word "farming" — different physics,
  hardware, and literature.
- Unlike irrigation, it has a **cheap bench prototype**: an LED, a jar, and some flour
  beetles. `main_question.md:53` already asks exactly that. It is not gated on owning a
  garden, so it does not belong behind an irrigation PARK.
- Keeping it here means this repo has two unstarted fronts instead of one parked one,
  which is how both end up looking dead.

Then record the move in `REFERENCE.md` and drop the section describing it.

---

## 5. [IMPROVEMENT] `decide()` plus a season-replay harness — blocked on items 1 and 3

**Do not start before 1 and 3.** This was task 1 on the 2026-09-23 list and task 5 on the
2026-10-09 list and has never been touched. It is ranked last deliberately, not forgotten.

The case for doing it without owning a sensor: a pure function plus a replay harness would
*prove* the rules are self-consistent before you spend money on tape and a tensiometer.
Feed it a synthetic season — a daily tension curve plus rainfall — and have it report total
applied inches per week. That would have caught item 1's defect mechanically instead of by
hand, twice.

```
decide(tension_cb, forecast_rain_in_24h, hours_since_last_irrigation) -> Decision
```

returning one of `IRRIGATE_110_MIN`, `RAIN_DELAY`, `HOLD_WET`, `TOO_SOON`.

Every constant is decided — cite the page in a comment, do not re-derive. The branch order
is already prose at `wiki/pages/minimum-inputs-irrigation-prototype.md:35-37`; transcribe
it. `TOO_SOON` uses the interval item 1 settles; the CSV columns come from item 3.

"Working" means: `python irrigation_rule.py --replay season.csv` prints weekly applied
inches and flags any week over the cap. A CLI that prints one decision for one hand-typed
reading is not worth the file — that is a calculator, and the numbers are already written
down.

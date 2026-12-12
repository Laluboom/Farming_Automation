# TODO — Farming_Automation

Verdict from the 2026-12-12 review: **PARK**, third consecutive time. The gate has not
moved and cannot move from inside this repo: what the research specifies is *physical* — a
raised bed, drip tape, a soil-water-tension sensor in the ground. None of it exists.

**What would have to be true to restart:** you own a tomato bed and a soil-water-tension
sensor (Watermark + reader, or a tensiometer) and have planted a row. It is December.
Northern-hemisphere tomato planting is ~May. The gate cannot open for roughly five months.

## The thing this review actually changed

**`next_review` is set to 2027-04-06, not ten days out.** This is a deliberate deviation
from the daily routine's default, and it is the most useful output of this review.

Three cycles of evidence say the same thing, and the third is the clearest:

| Review | Ranked #1 | Outcome | The 15-min doc chore |
|---|---|---|---|
| 2026-09-23 | "write the first code" | untouched | both shipped same day (`4c6af52`, `1f2ba6a`) |
| 2026-10-09 | frequency defect | untouched | shipped 07:55 same morning (`2a504b6`) |
| 2026-11-05 | frequency defect (as quick win) | **shipped** (`8a101e6`) | it *was* the quick win |

On 2026-11-05 the review committed at 07:34 and the doer committed at 07:55 — 21 minutes.
Then **nothing for 37 days.** The pattern is not "tasks get skipped"; it is narrower and
worse: *this repo completes exactly one ~15-minute markdown chore per review cycle, and
the review cycle is what generates the chore.* The loop is feeding itself. Reviewing a
parked, hardware-gated repo every ten days manufactures the churn it then reports on.

So: park it properly. The research does not rot — Penn State and Utah State agronomy will
say the same thing in April. Revisit when buying hardware is actually plausible. If you
want it back in rotation sooner, change one field in `last_run.json`.

## What this review found

The repo is far more finished than it looks, and that is a measurable defect.

Nine wiki pages carry a `## What Still Needs To Be Chosen` section. **27 of their 36
bullets are already answered elsewhere in the repo.** The 9 live ones collapse to **two**
real questions. A reader re-entering in April sees 36 open items and concludes the research
is 40% done; it is closer to 95% done. That gap is the entire re-entry cost, and items 1–3
below close it.

Dropped this review: the `decide()` + season-replay harness, ranked on all three previous
lists and never touched. Its stated justification was that it would have caught the
frequency defect mechanically — that defect was fixed by hand in `8a101e6`. Writing a
replay harness for rules you cannot field-test for five months, after declining to three
times, is padding. If hardware arrives, re-add it then.

---

## 1. `[QUICK WIN ~15min]` `[DOCS]` Delete the five fully-dead "What Still Needs To Be Chosen" sections

Five pages have sections in which **every single bullet is already answered.** No judgment
required — delete the heading and its bullets, or replace each with a one-line pointer to
`wiki/INDEX.md`. Verified bullet by bullet this review:

| Page | Lines | Why every bullet is dead |
|---|---|---|
| `minimum-inputs-irrigation-prototype.md` | 51–56 | crop → tomato; growing area → `canonical-bed-layout-...:27,28`; threshold → `first-threshold-...:30`; "meaningful rain" → `first-threshold-...:31` |
| `first-runtime-rule-for-outdoor-tomato-drip-irrigation.md` | 44–49 | recheck rule → `first-recheck-rule-...:26-30`; tape spec → `first-drip-tape-specification-...:27-30`; bed layout → `canonical-bed-layout-...:27-34`; logging → `first-logging-boundary-...:26-29` |
| `first-recheck-rule-after-a-tomato-drip-irrigation-event.md` | 45–50 | tape spec, bed layout, logging as above; second deeper sensor → `first-sensor-depth-...:30` |
| `first-drip-tape-specification-for-outdoor-tomato-irrigation-prototype.md` | 47–51 | bed layout, logging, second sensor as above |
| `first-wall-thickness-for-outdoor-tomato-drip-tape-prototype.md` | 43–48 | bed layout, logging, second sensor as above; "one exact forecast threshold" → `first-threshold-...:31` |

The second-sensor bullet is the one worth noticing: it appears as open on four separate
pages, but `first-sensor-depth-for-outdoor-tomato-irrigation.md:30` already answers it
outright — *"Expansion path: add a second sensor at about 18 to 24 inches once the
single-sensor prototype works."* Decided: later upgrade, not version one.

**Why it matters:** fifteen mechanical minutes removes 19 of the 36 phantom open items.
Highest value per minute in the repo, and it is the one task size this repo demonstrably
completes.

---

## 2. `[DESIGN]` Settle the mulch choice — the only substantive thing still genuinely open

**New this review.** `first-threshold-for-outdoor-tomato-irrigation.md:29` fixes surface
condition as *"bare ground or water-permeable mulch, so rainfall still matters."* That is
two options, not one — and **line 52 of the same file still lists the mulch choice as
undecided.** One page contradicting itself 23 lines apart.
`first-sensor-depth-...:50` and `canonical-bed-layout-...:54` repeat the open version.

This is not mere staleness, because two live rules hang off it:

- `first-threshold-...:22` records Penn State's finding that **under plastic mulch, weekly
  irrigation must be applied regardless of rain** — much of the rainfall never reaches the
  root zone. The 0.25 in rain-delay rule at `:31` is therefore *invalid* under plastic
  mulch, not merely tuned differently.
- `canonical-bed-layout-...:55` explicitly makes the 0.25 in cutoff provisional "once a
  mulch choice is fixed."

So the rain-delay rule — one of only four control rules in the whole prototype — rests on
an unmade decision. Scope: narrow `:29` to **one** surface condition, state plainly that
the plastic-mulch branch is out of scope for version one and why (it breaks the rain-delay
rule), and resolve `canonical-bed-layout-...:55` either way. The sources already on the
page contain the reasoning; this is reconciliation, not new research. ~30 min.

**Why it matters:** it also decides a line item on the buy list in item 3 — straw costs
money, bare ground does not.

---

## 3. `[DOCS]` Write `PROTOTYPE_SPEC.md` — the page that makes an April pickup cheap

Carried from 2026-09-23 and 2026-10-09, and under a five-month park it is the task with the
highest expected value on this list. If you re-enter this in spring, what decides whether
it goes anywhere is whether re-entry costs five minutes or an hour of reading 640 lines
across ten files.

Every number is settled, just smeared. All cites below re-verified this review:

- bed: raised, ~30 in wide, one trellised row, plants 18–24 in apart, beds on 4-ft centers,
  one 5/8 in tape line ~2 in off the plant line
  (`canonical-bed-layout-...:27,28,29,30,31,32,33,34`)
- tape: Toro Aqua-Traxx or equivalent, 5/8 in ID, 12 in emitter spacing, ~0.45 gpm/100 ft
  (`first-drip-tape-specification-...:27,28,29,30`), 10 mil wall (`first-wall-thickness-...:26`)
- sensing: one tension sensor at 6 in (`first-sensor-depth-...:29`); second sensor at
  18–24 in is explicitly a later upgrade (`:30`)
- trigger: irrigate at 25–30 cb (`first-threshold-...:30`), run 110 min (`first-runtime-rule-...:28`)
- rain delay: skip if ≥0.25 in forecast within 24 h (`first-threshold-...:31`)
- recheck: next day at a fixed time, never off the post-run reading, and **never sooner than
  48 h after the previous event** (`first-recheck-rule-...:26,27,30`)
- water budget: 1 in/week target, 348 min of drip time per inch, ~3 events/week
  (`first-runtime-rule-...:24,25,26`)
- log: daily reading, each runtime event, rainfall, rain-delay flag — fields still undefined
  (`first-logging-boundary-...:26-29`)

Split it into **"what to buy"** and **"the control rules."** The buy list *is* the gate —
make it a shopping list you could act on in one trip. Fold in item 2's mulch answer.

Do the finer half of the prune in the same pass: the remaining four pages
(`first-sensor-depth-...:46-51`, `first-threshold-...:47-52`,
`canonical-bed-layout-...:50-55`, `first-logging-boundary-...:45-50`) each keep one or two
live bullets, so they need reading rather than deleting. Then record the surviving open
questions — after item 2, just the log schema — in one place in `wiki/INDEX.md`.

Keep the ten pages as the sourced derivations; this is an index, not a replacement. ~1 h.

---

## 4. `[DESIGN]` Define the daily log schema — the research's own un-taken next step

Carried from 2026-11-05, untouched. `research_reports/last_run.json:14` records the research
agent's exact next baby step, never taken: *"Define the smallest concrete daily log schema
for version one, including field names for sensor reading, irrigation runtime, rainfall, and
rain-delay status."* The logging page decided *what* to record
(`first-logging-boundary-...:26-29`) but never in what columns — so the research stopped
mid-stride on its eleventh decision, not at a clean finish.

After items 1–3, this is the **only** genuinely open question left in the repo. All four
bullets at `first-logging-boundary-...:47-50` are live:

- the exact field list and file format (`:47`) — e.g. a CSV header
  `date, tension_cb, rain_in, rain_source, irrigated, runtime_min, delay_flag`
- measured vs forecast rainfall, or both (`:48`)
- whether runtime is also converted to applied inches (`:49`) — note 348 min/in from
  `first-runtime-rule-...:25` makes this a one-line derivation
- text log vs spreadsheet vs app screen (`:50`)

One short wiki page in the house format. **Why it matters:** it is cheap, it closes the
research thread honestly instead of leaving it dangling, and it is the last thing that can
be decided without owning hardware. Ranked below item 3 only because nothing consumes the
schema yet.

---

## 5. `[CHORE]` `light_pest_control/` — move it by hand or strike it from this list

Carried by all three previous reviews and never acted on. Worth being honest about why:
**the agent loop structurally cannot do it.** The reviewer may not touch git state and the
doer works in markdown; splitting a folder into its own repo needs `git mv` + `gh repo
create`. Listing it a fourth time will not change that.

What it is: 59 lines of good sub-questions (`light_pest_control/main_question.md`), a 996 KB
source PDF (Hori et al. on lethal short-wavelength light), and a wiki that correctly says it
has no pages. The PDF is ~83% of the repo's bytes.

The case for splitting it out stands: zero overlap with tomato drip scheduling beyond the
word "farming" — different physics, hardware, and literature — and unlike irrigation it has
a **cheap bench prototype** (an LED, a jar, some flour beetles;
`light_pest_control/main_question.md:53` asks exactly that). It is not gated on owning a
garden, so it should not sit behind a five-month irrigation park. Note that
`_INDEX.md:86` still refers to it by its pre-rename name `light_effects_on_insects`.

So: **ten minutes by hand, or delete this item.** Either is fine; carrying it a fourth time
is not.

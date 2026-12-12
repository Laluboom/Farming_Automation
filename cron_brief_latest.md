# Daily review brief — Farming_Automation (2026-12-12)

**Verdict: PARK** (third consecutive time), and `next_review` deliberately pushed to
**2027-04-06** rather than the usual ten days. That second part is the real output of this
review.

## What I looked at

All ten wiki decision pages in full, both `main_question.md` files, `wiki/INDEX.md` and
`CONVENTIONS.md`, `research_reports/last_run.json`, the previous `TODO.md` and
`REFERENCE.md`, `_INDEX.md` lines 62 and 86, and the git history. No browser check — there
is nothing to serve. The repo is still 33 tracked files: 30 markdown, 2 JSON, one PDF, and
**zero executable files**, unchanged across all three reviews.

## The good news first

The 2026-11-05 quick win actually shipped. The 2.2x over-watering defect — the 110-minute
runtime was derived assuming 3 events/week while the recheck rule permitted a run every
24 h — is genuinely closed. `first-recheck-rule-...:30` now carries the 48-hour minimum
inter-event floor and `first-runtime-rule-...:27` carries the back-reference. I read both;
they're correct. That had been ranked #1 and skipped twice before being reframed as a
15-minute edit, and the reframing worked.

Minor irony worth recording: `REFERENCE.md` was written in the review commit at 07:34 and
the fix landed at 07:55, so the "Known defects" section went stale 21 minutes after being
authored. It still listed the defect as open. Fixed in this pass, along with its claim that
the last commit was 2026-10-09.

## The main finding: this repo looks far less finished than it is

Nine of the ten pages carry a `## What Still Needs To Be Chosen` section. I counted the
bullets: **36 total, and 27 of them are already answered elsewhere in the repo.** Five of
the nine sections are 100% dead and can simply be deleted.

The clearest single example: *"whether a second deeper sensor should be part of version one
or remain a later upgrade"* appears as an open question on **four** separate pages — yet
`first-sensor-depth-for-outdoor-tomato-irrigation.md:30` answers it outright: *"Expansion
path: add a second sensor at about 18 to 24 inches once the single-sensor prototype works."*
Four phantom open items from one overlooked line.

This matters because it *is* the re-entry cost. Someone opening this repo in April counts 36
unresolved decisions and concludes the research is maybe 40% done. It's closer to 95%. The
nine live bullets collapse to **two** real questions.

## The one substantive thing still open

Besides the log schema, it's the mulch choice — and it's a genuine contradiction, not just
staleness. `first-threshold-for-outdoor-tomato-irrigation.md:29` fixes the surface condition
as "bare ground or water-permeable mulch" (two options, not one) while **line 52 of the same
file** still lists the mulch choice as unchosen.

It's not cosmetic because a live control rule hangs off it. Line 22 of that page records
Penn State's finding that under plastic mulch, weekly irrigation must be applied *regardless
of rain*, since most rainfall never reaches the root zone. So the 0.25 in rain-delay rule at
line 31 isn't mistuned under plastic mulch — it's invalid. And
`canonical-bed-layout-...:55` independently flags the 0.25 in cutoff as provisional "once a
mulch choice is fixed." One of only four control rules in the prototype rests on a decision
nobody made.

## Why I moved the review date out five months

Three cycles now say the same thing, and the third says it most clearly. The pattern isn't
"tasks get skipped" — it's narrower: **this repo completes exactly one ~15-minute markdown
chore per review cycle, and the review cycle is what generates the chore.**

- 2026-09-23: task 1 ("write the first code") untouched; both 15-min doc chores shipped
  within hours.
- 2026-10-09: task 1 untouched; the 15-min `INDEX.md` fix shipped at 07:55 the same morning.
- 2026-11-05: the frequency defect was reframed *as* the quick win and shipped in 21
  minutes. Then nothing for 37 days.

The loop is feeding itself. The gate on this project is physical — you need a tomato bed and
a soil-water-tension sensor in the ground — and nothing inside the repo can move it. It's
December; planting is around May. Reviewing a hardware-gated repo every ten days for the
next five months would manufacture roughly fifteen more markdown chores and zero progress.
So: park it properly, revisit 2027-04-06 when buying hardware is actually plausible. The
research doesn't rot — Penn State and Utah State agronomy will say the same thing in spring.
One field in `last_run.json` puts it back in rotation sooner if you disagree.

## What I'm proposing

1. **[QUICK WIN ~15min]** Delete the five fully-dead open-questions sections. Mechanical, no
   judgment needed, kills 19 of the 36 phantom items.
2. **[DESIGN]** Settle the mulch choice and explicitly rule the plastic-mulch branch out of
   scope for v1. ~30 min of reconciling sources already on the page.
3. **[DOCS]** `PROTOTYPE_SPEC.md` — "what to buy" plus "the control rules." Carried twice,
   and under a five-month park it's the highest-value item here: the buy list is the gate.
   Fold in the mulch answer and prune the remaining four pages in the same pass.
4. **[DESIGN]** The daily log schema — the research agent's own un-taken next step
   (`research_reports/last_run.json:14`), and after 1–3 the only genuinely open question in
   the repo.
5. **[CHORE]** `light_pest_control/` — move it by hand or strike it. It's been listed by all
   three reviews because the agent loop *structurally cannot do it*: the reviewer may not
   touch git state and the doer works in markdown, while the split needs `git mv` +
   `gh repo create`. A fourth listing won't help. (`_INDEX.md:86` also still calls it by its
   pre-rename name.)

**Dropped:** the `decide()` function plus season-replay harness, ranked on all three previous
lists and never touched. Its justification was that it would have caught the frequency defect
mechanically — that defect is now fixed by hand, so the justification is spent. Writing a
replay harness for rules you can't field-test until May, after declining three times, is
padding. Re-add it if hardware shows up.

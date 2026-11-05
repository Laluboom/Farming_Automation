# Farming_Automation — review brief, 2026-11-05

## What I looked at

All ten wiki decision pages in full, both `main_question.md` files, the research agent's
`latest_report.md` and `research_reports/last_run.json`, the wiki index and conventions,
`light_pest_control/`, and the git history. No browser check — there is no web app here,
and no code of any kind. The repo is 33 tracked files: 30 markdown, 2 JSON, one PDF.

I re-derived the previous review's central claim rather than inheriting it, and
re-checked every line citation. Several had drifted by a line or two.

## What I found

**The 2.2x over-watering defect is real and still open.** The 110-minute runtime was
derived by splitting a 1-inch weekly target across "about 3 irrigation events per week"
(`first-runtime-rule-...:26`). But the recheck rule rechecks the next day (`:27`) and
permits a full run then if the sensor has dried to 25–30 cb (`:29`). Using the page's own
Penn State figure of 348 min per inch, each event applies 0.316 in — so 7 events/week is
2.21 in against a 1 in/week target. Nothing anywhere caps frequency or weekly volume.

**But it does not need an hour of research, which is the useful new thing.** Previous
reviews framed the fix as "author a new sourced page choosing between a minimum interval,
a rolling cap, or a shorter runtime." That framing is why it never happened. The answer
is already on the pages: `first-runtime-rule-...:26` wants events "every 2 to 3 days" and
`first-recheck-rule-...:40` says soils need "about 1 to 2 days to drain back toward field
capacity." The intersection is ≥48 hours. Writing that down reconciles two existing
sourced figures — it invents nothing. That is a 15-minute edit, so it is now the quick win.

**The research did not finish, and `REFERENCE.md` was covering that up.** It claimed the
agent "stopped with every number chosen." Not so:
`research_reports/last_run.json:14` names an exact next step never taken — define the
daily log schema — and `first-logging-boundary-...:47-49` lists four open sub-decisions.
The logging page settled *what* to record but never the columns. So the replay harness
everyone keeps proposing is blocked on two undefined things, not one: the interval and the
CSV schema. I have corrected `REFERENCE.md` and made the schema its own task.

**The completion pattern is now unambiguous.** Only ~15-minute markdown tasks ever get
done here. The 2026-10-09 review's task 1 is untouched 27 days on, while its 15-minute
`INDEX.md` fix shipped at 07:55 that same morning. The 2026-09-23 review had the identical
shape: task 1 ("write the first code") untouched, both doc chores done within hours. The
repo has been inert since 2026-10-09, and this review itself ran 17 days past its
scheduled date.

## What I am proposing

**Verdict: PARK, re-affirmed.** Nothing has changed to justify REVIVE — no bed, no sensor,
no commits. It is not RETIRE either: ten extension-service-sourced pages on tomato drip
scheduling are genuinely good work that will say the same thing next season. The gate is
physical, and it is honest to say so for a third time.

What I changed is the shape of the list, not the verdict. The frequency fix is now the
quick win rather than an hour-long design task, because the sources already decided it and
because 15 minutes is demonstrably the only size this repo completes. Below it: the
one-page `PROTOTYPE_SPEC.md` build sheet (still the right call, more so under PARK), the
new log-schema task, and the `light_pest_control/` split.

On that last one — it has been offered as a two-way choice twice and neither option was
taken, so I am recommending one outright: **split it into its own repo.** Unlike
irrigation it has a cheap bench prototype (an LED, a jar, flour beetles — its own
`main_question.md:53` asks exactly that), so it is not gated on owning a garden and should
not be parked behind one. Leaving it here gives this repo two unstarted fronts instead of
one parked one, which is how both end up looking dead.

The `decide()` function stays last and explicitly blocked. It has been proposed three times
now; ranking it first again would just be the fourth.

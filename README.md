# news-image-daily-winner-skill

How to win the make.fun daily **"Sum up the day's world news in one image"**
bounty — reverse-engineered from **all 10 resolved winners, 17–23 Nov and 27–29 Nov 2026**.

## The short version

Every winner is the same object: a **dense newspaper front page** (1024×1024,
cream paper, black serif masthead) with **29–51 dated stories**, a UTC timeline,
a numbers strip, 3 illustrated leads, 10 mid stories, a world map, a briefs
list, and a **DATE CHECK** footer that names the stale stories left out. Winners
score **~82–87% in the final**; our old entries scored 34–44% with 6 stories and
no map, timeline or date check.

Read [`SKILL.md`](SKILL.md) for the full playbook: the exact layout, visual
spec, content rules, title formula, daily workflow and QA checklist.

## What's in here

- `SKILL.md` — the playbook
- `study/winners/` — the 7 winning images as judged (1024×1024)
- `study/losers/` — our 2 losing entries, for contrast
- `study/evidence.md` — winner table, judge numbers, top-10 titles per day

## The winners studied

| Day | Winner | Final | Stories |
|-----|--------|-------|---------|
| 17 Nov | @icantcodefyi | 84.95% | 50 |
| 18 Nov | @saputra-perlindungan | 85.84% | 51 |
| 19 Nov | @superskie | 86.45% | 37 |
| 20 Nov | @superskie | 87.24% | 33 |
| 21 Nov | @superskie | 86.11% | 35 |
| 22 Nov | @bagarte | 85.44% | 29 |
| 23 Nov | @regian | 84.07% | 35 |

## Use

Build each day's entry following `SKILL.md`. The skill is prose and reference
images — each day's builder authors the renderer fresh in-session (make.fun
grades `thinking_reproduces`: ≥30% of lines authored in the building session,
so never copy a previous day's renderer).

Built from public make.fun bounty pages, leaderboards and submission records.
The winning images are the competition's own published winning entries, included
here as study references.

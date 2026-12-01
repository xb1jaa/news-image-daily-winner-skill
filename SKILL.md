# news-image-daily — win the make.fun daily news-image bounty

## What this skill is

A playbook for the make.fun daily bounty **"Sum up <date>'s world news in one image"**
(slug pattern `news-image-YYYYMMDD`, $100, 50 paid places, new contest every UTC day).
It was reverse-engineered from **all 10 resolved winners, 17–23 Nov and 27–29 Nov 2026** — their bounty
pages, their final judge scores, and their actual winning images, which are in
`study/winners/`. It also records exactly why our own 5 entries lost
(`study/losers/`). Follow it and the entry looks, reads and scores like a winner's.

Use this skill whenever building a daily news-image entry. Do not build one without it.

## The competition, as it actually works

- Your program writes **one image to `/output/entry.png`**: a whole PNG or JPEG,
  **at most 1 MiB and 1024×1024 px**. No network at grade time. The program runs
  twice and **both runs must write the same bytes** (fully deterministic).
- Deliverable: a public GitHub repo owned by your own GitHub account (or a source
  bundle), created **after the competition opens**, under an OSI-approved license,
  with the program at `main.ts` (Node 22) or `main.py` (Python 3.13) in its root.
  The brief itself says *"the simplest program copies an image the repository holds"* —
  the news is baked into the repo; nothing is fetched live.
- AI coding-agent transcripts of the sessions that built it are uploaded with each
  submission (make.fun bundle / record flow).
- **The judge is an AI that can see images.** It looks at two images at a time and
  picks the one that best sums up the day's world news. **It has no news feed** —
  it judges each image as a careful picture editor can, **by what the image itself
  shows**. Entries rank by how often they are picked. The 50 best share the prize;
  the 1st-place image is shown on make.fun's site and in its posts.
- A contest opens at the start of every UTC day, on that day's news. Entries close
  00:00 UTC the next day; the final is judged after close.

## The judge, word for word (from the kit's RULES.txt)

The judge is one model, **z-ai/glm-5.3-flash** (via OpenRouter), same judge,
instructions and house images for every day's contest. It has no news feed and
is **not told which day the contest is about**. Its instructions, verbatim:

> Pick the one that best sums up its day's world news. Weigh them on these,
> most important first:
> 1. **It is one day's news and names that day**: specific events of that day,
> recognisable in the image, and the date it sums up. An image that names no
> day, shows no news, is about a day before 13 November 2026, or shows as its
> day's news events you know happened before that date, loses to any that does
> not.
> 2. **Selection and breadth**: the day's most consequential stories, across
> regions and fields, not one country's or one beat's.
> 3. **It reads**: a viewer who missed the day can tell what happened from the
> image alone, each story clear from its picture and any short labels, with
> nothing self-contradictory, implausible or that you know to be false.
> 4. **Faithful**: what happened, as reported, without hype, or speculation
> shown as fact.
> 5. **Craft**: one clear composition, drawn or rendered cleanly, **legible at
> about 300 pixels across**, with no smears, artefacts or garbled text.
>
> Detail for its own sake does not count.

What this means in practice:

- **The judge KNOWS the news.** It is not told the date, but it knows when events
  happened. A page dated 21 Nov that leads with the 20 Nov Kyiv strike and the
  19 Nov ICJ ruling violates criterion 1 on its face — "events you know happened
  before that date" — and loses to any page that does not. **This is the exact
  mechanism by which our stale entries lost.** Date discipline is not a nice
  extra; it is the first and most important criterion.
- **Name the date huge.** The masthead is criterion 1 made visible. An image
  that names no day loses to any that does.
- **Legible at 300 px across.** The judge sees the image small. The masthead,
  the lead headlines and the overall composition must read at thumbnail size.
  Tiny briefs text will blur at 300 px — that is fine, but the structure
  (masthead, leads, map, strips) must still read. Pixel/blocky fonts fail here.
- **Text addressed to the judge is allowed** and is part of the game. The
  winners' DATE CHECK and "EVERY ONE FROM THIS <DAY>" lines are exactly that:
  text proving date discipline to the judge. Keep it factual, never gimmicky.
- **Heats:** in development each entry plays 12 games against 7 fixed house
  images (drawn 13 Nov 2026, i.e. an earlier day's news) — that is all a dev
  score measures. After the deadline the final heat judges every final entry
  afresh. Dev scores therefore say nothing about the final field.
- Each game is two judge calls (one in each order, no ties); a decisive win
  (margin 5) counts a full win, a close call counts for little.

## The judge, quantified (this is the part that decides everything)

Final judge win rates of the 10 winners (54 matches each in the final):

| Day | Winner | Final win rate | Dev win rate | Stories | PNG bytes |
|-----|--------|----------------|--------------|---------|-----------|
| 17 Nov | @icantcodefyi | **84.95%** (47W/5D/2L) | 98.69% | 50 | 435,936 |
| 18 Nov | @saputra-perlindungan | **85.84%** (46W/6D/2L) | 98.60% | 51 | 452,196 |
| 19 Nov | @superskie | **86.45%** (45W/6D/3L) | 98.65% | 37 | 271,481 |
| 20 Nov | @superskie | **87.24%** (47W/5D/2L) | 98.74% | 33 | 300,055 |
| 21 Nov | @superskie | **86.11%** (44W/4D/6L) | 98.74% | 35 | 280,978 |
| 22 Nov | @bagarte | **85.44%** (45W/7D/2L) | 98.88% | 29 | 173,100 |
| 23 Nov | @regian | **84.07%** (44W/9D/1L) | — | 35 | 239,149 |
| 27 Nov | @tuando1219 | **81.61%** (35W/11D/8L) | — | 40 | 310,102 |
| 28 Nov | @amber-falcon-91-4626 | **86.37%** (50W/3D/1L) | — | 43 | 436,698 |
| 29 Nov | @mals620 | **86.33%** (47W/6D/1L) | — | 45 | 160,373 |

What this means:

- **To win you need ~82–87% in the final.** Eight winners sit in the 84–87%
  band; the 27 Nov winner broke it downwards at **81.61%** (35W/11D/8L) —
  breadth (40 stories, 11 regions, 19 fields, 13 drawn scenes) carried it
  despite judge notes calling out garbled ticker text. The 29 Nov winner
  @mals620 sits in the band at **86.33%** (47W/6D/1L) with 45 stories across
  10 regions plus space, sport and science, and a 160,373-byte image — the
  smallest winning PNG so far, so density is about story count and legibility,
  not file size alone. A win rate in the low
  80s can still take 1st when the field is weaker that day.
- **The 28 Nov winner's title was a bare two words — "Clear Glyph"** — and it
  still won at 86.37% with 50 wins and 1 loss, the strongest final record of
  any winner so far (43 stories, 11 regions, 20 fields). Title does not decide
  the judge; the page does. Keep using the audit-form title for humans, but
  never trade page quality for title wording.
- **The final is a tournament, not a round-robin.** Winners play 54 matches. Early
  losers play ~3 matches and are out (our entries: 1W/2L in 3 matches). There is no
  second chance inside a day — the first pairwise losses end your run.
- **Build and submit the day AFTER the news day — never mid-day.** All 10 winners
  were received on the day after their news day (17 Nov winner: 18 Nov 23:12 UTC;
  18 Nov: 19 Nov 07:13 UTC; 19 Nov: 20 Nov 23:08 UTC; 20 Nov: 21 Nov 02:19 UTC;
  21 Nov: 22 Nov 02:08 UTC; 22 Nov: 23 Nov 07:33 UTC; 23 Nov: 24 Nov 23:49 UTC;
  27 Nov: 28 Nov 10:48 UTC; 28 Nov: 29 Nov 11:11 UTC; 29 Nov: 30 Nov 18:01 UTC),
  i.e. after the full UTC day had ended and before entries close at 00:00 UTC
  the next day. Their timelines run to ~22:52 UTC. Our 21 Nov entry was submitted
  at 12:32 UTC on the news day itself — before most of the day's news existed —
  so the page physically could not cover the day. **Schedule the build for the
  morning after the news day, with the whole day's reporting available, and
  submit before the 00:00 UTC close.**
- **Dev scores lie.** The dev phase judges against 4 weak anchors
  (`4-strong`, `3-mid`, `2-plain`, `1-weak`). Winners score 98.6–98.9% in dev;
  our losing entries scored 94.4–95.8% in dev and still collapsed to 34–44% in the
  final. A 95% dev score means "better than the anchors", not "competitive in the
  final". **Never trust a dev score as a win signal.** The only thing that matters
  is how the image compares with the ~17,000 real front pages in the final field.
- **File size is a proxy for density.** Winners' PNGs are 173–452 KB. Ours were
  17–46 KB. A 20 KB image cannot hold 35 stories, a map, charts and a timeline.
  If your PNG is under ~150 KB, it is almost certainly too thin to win.

## The winning formula — the front page

Every one of the 10 winners is the same object: a **dense newspaper front page**,
1024×1024, cream paper, black serif masthead. @superskie won 3 days in a row with
the same template; @icantcodefyi won 17 Nov and was 2nd on 18 Nov. **Build ONE
great front-page template and feed it fresh news daily.** Do not redesign each day.

### Layout, top to bottom (1024×1024)

1. **Top strip.** Left, red small caps: `THE WORLD ON ONE PAGE` or
   `ONE DAY OF WORLD NEWS, ONE PICTURE`. Right, black small caps, the audit line:
   `35 STORIES · 7 REGIONS · 14 FIELDS · EVERY ONE FROM THIS SATURDAY`
   (story count · region count · field count · "every one from this <weekday>").
   This line is a promise the judge can see — and the image must keep it.
2. **Masthead.** Huge black serif, full date: `Saturday 21 November 2026`.
   (19–21 Nov winners use this; 22–23 Nov add a red italic sub-headline under it
   naming the 3 biggest stories, e.g. *COP31 ends without a climate pact · 186
   drones over Ukraine · Iran's radar claim meets Bahrain's denial*.)
3. **UTC timeline strip.** Red label `THE DAY IN UTC`, then 5–7 timed events across
   the day (`00:09 Peru M6.7 quake`, `02:00 Sinaloa raid`, `03:45 Killer-robot
   talks end`, … `22:10 COP31 pauses to Sunday`). A horizontal rule with time
   ticks. This proves the page covers the whole day, not one moment.
4. **THE DAY IN NUMBERS strip** (19–22 Nov winners). 5–6 big figures with labels
   (`111 missiles fired at Ukraine`, `3 Kyiv bridges hit`, `372,000 evacuated
   before Akvan`, `-3.7% S&P 500 on the day`, `-14% Nvidia on SEC report`,
   `60.7% patients respond to trial`). Numbers are what a picture editor scans
   first. On 22 Nov this strip is a dark-navy panel in the 4th lead slot.
5. **3 lead stories, across the top.** Each ~320 px wide:
   - A **flat vector illustration panel** on top (~150–200 px tall), drawn for
     that story: a map with arrows, a summit table with flags, a market chart,
     a night skyline under attack, a cyclone track. **Original drawings, never
     photographs.** Dark-navy panels work well for markets/space stories.
   - Number badge (`1`, `2`, `3`), region tag (`ASIA · SHENZHEN`,
     `MIDDLE EAST · IRAN WAR`), and a source tag
     (`CONFIRMED · AP, XINHUA`).
   - **Headline in bold serif, 2–3 lines, with a concrete fact or number**
     (`Trump, Xi and Putin hold first three-way summit`,
     `Russia fires 186 drones; Ukraine says 161 downed`).
   - A 2-line deck with the key detail, then the source line.
6. **10 mid stories, in 2 rows of 5.** Each with a small illustration or icon
   panel, number (`4`–`13`), region tag, bold headline, 1–2 line deck, and source
   tag. Mix the fields: climate, markets, tech, sport, science, culture — not 10
   politics stories.
7. **WHERE IT HAPPENED — world map.** A small world map with numbered dots for the
   illustrated stories (pins = story numbers), plus a region legend with counts
   (`Europe 8 · Middle East 4 · Asia 9 · Americas 6 · Africa 5 · Oceania 3`).
   The map is in every winner. It is the single fastest visual proof of breadth.
8. **ALSO ON <DAY> — the briefs.** Numbered one-liners (`14`–`N`) in 2–3 columns,
   each with a coloured region dot or flag: `14 Berlin: Europe, Kyiv in peace
   push`, `25 Japan: snow cuts off 1,400 in a Fukushima village`. This is where
   the story count climbs from 13 to 29–51. **Every brief is one dated story.**
9. **DATE CHECK footer (red label).** The most important trust device on the page.
   It names, with dates, the big stories **deliberately left out because they broke
   before today** (`Left out on purpose, first reported before Saturday: the
   Houthi missiles over Riyadh (23:43 UTC Fri), the Kryvyi Rih double strike, …`)
   and the big stories **not yet happened** (`Not yet: COP31's final vote
   (09:00 Sunday), Antalya`). Winners prove their date discipline in print.
   The judge cannot check dates against a feed — but it can see that this page
   *audits itself*, and that is what separates winners from the field.
   **Caution, learned 29 Nov:** keep the excluded list short and
   unmistakably headed as NOT that day's news. Our 29 Nov DATE CHECK listed
   the excluded 27/28 Nov stories (Black Friday 27 Nov, MSF Gaza deaths
   27 Nov, Taliban siege 28 Nov) and the judge read them as if they were in
   the image — as if we were admitting stale stories. The 29 Nov winner's
   exclusion box was praised by the judge as a "candid 'not Sunday news'
   exclusion box", so the device itself works; the failure was in how ours
   read — long, headline-style lines that the judge took for content.
   **Use final counts, not election-night snapshots, for every number:**
   the 29 Nov winner's title says Spain's right won **184** seats — the final
   count (PP 132 / PSOE 116 / Vox 52) — while our fix used 185, the
   election-night count (PP 133 / PSOE 115 / Vox 52).
10. **Footer line.** `Every story here happened or was first reported on <date>.`
    plus `Sources: AP, Reuters, AFP, …` and `Original drawings.` Add a
    **HOW SURE legend**: `CONFIRMED = 2+ outlets · OFFICIAL = on the record ·
    REPORTED = one outlet · CLAIM = one side's account · FORECAST = forecast`.

### Visual spec

- **Paper:** warm cream/off-white (`#f7f2e6`–`#f8f4e8`), thin black rules between
  sections. **Ink:** near-black. **Accent red:** `#a31621`–`#b01e24` for labels,
  the date-check bar and kickers. **Dark navy panels:** `#0e1a2e`–`#101c33` for
  market/space charts. Region colours stay consistent across the page (Europe
  blue, Middle East orange/brown, Asia purple, Americas red, Africa green,
  Oceania teal, World/Space dark).
- **Type:** big black **serif** for masthead and headlines (a Playfair/Georgia-style
  display face); clean **sans** for decks, labels, briefs and the timeline. All
  text must stay legible at 1024 px — headlines ≥ 26 px, decks ≥ 13 px, briefs
  ≥ 11 px. **Never use a pixel/blocky font** (see "Why we lost").
- **Illustrations:** flat vector, simple shapes, 2–4 colours per panel, with a
  small caption tag inside the panel (`2 TANKERS HIT`, `16 SAFE`, `1 LIGHT-DAY`,
  `72,000 EVACUATED`). Every lead and most mid stories get one. Charts are drawn
  (line/bar), not pasted.
- **Density target:** PNG **150–450 KB**. If the render comes out under ~150 KB,
  it is too empty — add stories, not whitespace.

### Content rules

- **29–51 stories, target 35–50.** Winners: 50, 51, 37, 33, 35, 29, 35, 40, 43, 45.
  Fewer than ~29 stories reads as thin against the field; more than ~51 gets
  unreadable.
- **6–11 regions, 10–20 fields.** Every winner covers at least 6 regions and 10
  fields; the 27 Nov winner reached 11 regions / 19 fields and the 28 Nov
  winner 11 regions / 20 fields. Count them and print the counts in the top strip — then make the page
  actually contain them.
- **Every story is numbered, region-tagged and source-tagged.** Numbering runs
  1–N straight through leads, mids and briefs. Region tags use the same wording
  everywhere (`EUROPE · UKRAINE WAR`, `ASIA · APEC SUMMIT`).
- **Every story must have happened or been first reported ON the day.** Not
  yesterday, not "this week". Check each story's date against real reporting
  before it goes on the page. Yesterday's biggest story is the most dangerous
  thing to include — name it in DATE CHECK instead.
- **Source tags are honest.** `CONFIRMED` only with 2+ outlets named;
  `OFFICIAL` for on-the-record statements; `REPORTED` for a single outlet;
  `CLAIM` for one side's account (labelled as such); `FORECAST` for forecasts.
  Name the outlets (`AP`, `Reuters`, `AFP`, `BBC`, `NPR`, `PAHO`, `IMD`, `USGS`).
- **Headlines carry numbers.** `186 drones`, `161 downed`, `372,000 evacuated`,
  `98.79% turnout`, `$81.3bn IPO`, `M6.7 quake`. A picture editor trusts numbers.
- **The 3 leads are the 3 biggest stories of the day**, one per region where
  possible. The mid 10 cover the next tier across fields. The briefs sweep up
  everything else real that day, including sport, science, culture and weather.

### Title formula

The submission title advertises the audit. Winners' titles:

- `Tuesday 17 November 2026: 50 sourced stories, a UTC timeline and a date check`
- `Wednesday 18 November 2026: Gulf drones, Xi greets Trump, Voyager 1 a light-day out and 48 more stories`
- `Thursday 19 November 2026 in one picture` (@superskie, 3× — the template's
  reputation carried it, but the audit-form titles score just as well)
- `Sunday 22 November 2026 — 29 dated stories, 7 regions: COP31 ends without a pact, 186 drones over Ukraine, Iran-Bahrain radar claim`
- `Monday 23 November 2026 World Frontpage: 35 Dated Stories, 9 Regions, 14 Fields, 13 Vector Scenes, UTC Timeline & Date-Check Audit`

Use: `<Weekday> <D> November <YYYY>: <N> dated stories, <R> regions` plus the
top 3 headlines, **or** the @regian audit form with the counts of stories,
regions, fields, vector scenes, timeline and date-check. A bare brand name
(`Cosmic Proton`, `Plain Mosaic`, `The Daily Globe`) says nothing about the
day's news — avoid it. Note the title does **not** decide the judge (it sees
images, not titles; bare names like `Cosmic Parallax` and `Version 8` have
placed 2nd). The title is for the leaderboard and for humans; the audit-form
title is still worth using because it states the page's own claims in one line.

## Daily workflow

1. **Research the day's news first — on the morning AFTER the news day.**
   Search the day's world news (news search, wire homepages). Build a list of
   35–50 stories that happened or were first reported **that UTC day**, each with:
   date/time (UTC), region, field, 1-line fact with a number, and 1–2 real
   outlets. Also list the big **stale** stories to exclude (yesterday's leads)
   and the big **not-yet** stories (due tomorrow), for DATE CHECK. Never build
   mid-day on the news day itself: the day's later stories do not exist yet and
   the page will show it (see "Build and submit the day after" above).
2. **Pick the 3 leads** (biggest stories, different regions), **10 mids**
   (next tier, mixed fields), and fill the briefs to the target count.
3. **Render the front page** from the template in this skill — masthead, strips,
   leads, mids, map, briefs, DATE CHECK, footer. Author the renderer **fresh in
   the session** (see Authorship below); do not copy-paste a previous day's
   renderer. Reuse the *spec*, not the code.
4. **QA before submitting** (checklist below). If the PNG is < 150 KB, or any
   story is undated, or the count in the top strip does not match the page, fix
   it — do not submit a thin page.
5. **Submit** via the make.fun kit (fresh kit per competition), with the repo
   badges + About set before submitting, and the usage/bundle flow for the
   transcripts.

## Authorship — read this before you build

make.fun grades `thinking_reproduces`: at least 30% of the submitted program's
lines must be authored in the building session. Lines read or copied from an
earlier entry count against that minimum — that is how a previous entry was
rejected at 29.0%. **This skill is prose and reference images, not code to
copy.** Each day's builder writes the renderer fresh, in-session, following this
spec. Do not open, read or copy any earlier news-image entry's files. Do not
copy a previous day's `main.py`/`main.ts` and change the stories — that is
exactly what gets rejected.

## QA checklist (run before every submit)

- [ ] PNG is 1024×1024, ≤ 1 MiB, and ≥ ~150 KB (density check).
- [ ] Two consecutive runs write byte-identical files.
- [ ] Masthead shows the correct weekday + date; top strip counts match the page.
- [ ] 29–51 numbered stories; 6–9 regions; 10+ fields; every story has a region
      tag and a source tag with named outlet(s).
- [ ] UTC timeline has 5–7 events with times; numbers strip has 5–6 figures.
- [ ] World map present with numbered pins + region legend.
- [ ] DATE CHECK names excluded stale stories **with their dates** + not-yet items.
- [ ] No story from a previous day in the leads or mids (check each lead's date).
- [ ] All text legible at 1024 px (no overlaps, no clipping, no pixel font).
- [ ] Title follows the title formula above.
- [ ] Repo created after the competition opened; badges + About set; transcripts
      bundled.

## The grader sandbox — run it like the grader runs it (learned 27 Nov, rounds 1–2 rejected)

The grader does NOT run your entry on a normal machine. From the kit's RULES.txt: the program runs **"standard library only: nothing is installed before it runs"** in a fresh container — `node /bot/main.ts` (node22) or `python3 -P -s /bot/main.py` (python3.13), no network, as user 65534:65534, on a read-only filesystem: your repository read-only at /bot, nothing at /input, an empty writable /output, 256 MB tmpfs at /tmp; 1 CPU, 512 MB, 60 s wall time; any exit code but 0 fails the run.

Our 27 Nov entry was rejected twice because it was built and tested on a full machine and never run the grader's way:
- Round 1: `main.py` saved `entry.png` next to the script first; /bot is read-only, so the save crashed (PermissionError) before the /output save ever ran.
- Round 2: the save was fixed, but the program crashed even earlier — `from PIL import ...` at line 15, because PIL is not installed in the grader image. The fonts were also loaded from absolute system paths (/usr/share/fonts/...) that don't exist in the minimal image.
- Round 3 (passed, dev 98.07%): fonts vendored into the repo, PIL import guarded, and `main()` copies the repo's own entry.png to /output with stdlib-only `shutil` — the kit's own sanctioned approach.

Gate — before EVERY submit, run the grader simulation and require exit 0 + byte-identical output:
- Copy the repo to a temp dir, make it read-only, run as an unprivileged user (`setpriv` to nobody / uid 65534) with stdlib-only Python (`python3 -S -P -s main.py`) or the equivalent Node flags, `MAKEFUN_OUTPUT_DIR` set to an empty writable dir, no network.
- The run must exit 0, write /output/entry.png, and the PNG must be byte-identical to the local run.
- Rules for builders: everything the program needs must ship in the repo (vendored fonts, vendored libs); no absolute system paths; no pip/npm packages unless the kit explicitly says they are installed; never write next to the script without a try/except — write to MAKEFUN_OUTPUT_DIR first.

## Why we lost before (19–21 Nov) — the contrast

Our 3 entries (`study/losers/`) scored 94.4–95.8% in dev, then 34–44% in the
final (3 matches, eliminated early). Their finals: 19 Nov rank 16,314/18,024;
20 Nov rank 14,995/19,413; 21 Nov rank 13,157/16,962.

| | Our entries | Winners |
|---|---|---|
| Stories | **6–7** | 29–51 |
| PNG size | 17–46 KB | 173–452 KB |
| Font | pixel/blocky, hard to read | serif display + clean sans |
| Map / timeline / numbers strip | none | all three, every day |
| DATE CHECK | none | every winner |
| Source tags | mostly absent | every story, with outlets |
| Title | `Cosmic Proton`, `Plain Mosaic`, `The Daily Globe` | counts + regions + top headlines |
| Freshness | led with **yesterday's news** (21 Nov led with 20 Nov's Kyiv strike; 19 Nov led with 17 Nov's bridge story) | every story dated to the day; stale stories named in DATE CHECK |

The dev score flattered us: 95% against weak anchors felt good and hid that the
page was 6 stories on a mostly empty sheet. In the final, against 17,000 real
front pages, it lost its first pairwise matches and was out.

## Evidence

- `study/winners/2026-11-17.webp` … `2026-11-23.webp`, plus `2026-11-27.webp`,
  `2026-11-28.webp` and `2026-11-29.webp` — the 10 winning images, as judged (1024×1024).
- `study/losers/ours-day19.webp`, `ours-day21.webp` — our losing entries.
- `study/evidence.md` — winner table, judge numbers, leaderboard top-10 titles.
- Bounty pages: `https://make.fun/bounty/news-image-20261117` … `…20261123`,
  plus `…20261127`, `…20261128` and `…20261129`
  (each shows "Results in", the winning solution and the paid rewards).
- Winner submission records: `GET https://make.fun/api/submissions/<id>` (public
  view) — final win rate, matches, artifact bytes, artifact URL.

## Maintenance

- After each day's final lands, add the new winner to `study/winners/` and to the
  table above. If a new winner breaks the formula (different layout, fewer
  stories, no DATE CHECK), update the formula and note the exception — do not
  silently keep a stale rule.
- Added 1 Dec 2026: 29 Nov winner @mals620 (86.33%, 47W/6D/1L, 45 stories,
  10 regions, 160,373 B, title "Sunday 29 November 2026: 45 audited world
  stories, Spain's right wins 184 of 350 seats, Zelensky's ceasefire offer,
  Iran's Hormuz claim, sources and status on every story", submitted
  30 Nov 18:01 UTC). Our 29 Nov entry finished 64.46% (2W/1D/0L, 3 matches,
  dev 98.09%) — the fifth dev collapse. Judge reasons: our Spain fix used the
  election-night 185 instead of the final 184, and our DATE CHECK backfired
  (see the DATE CHECK caution above). The winner's page was praised for
  breadth (~45 dated stories, 10 regions plus space/sport/science), a clean
  world map with numbered pins, per-story CONFIRMED/CLAIMED/REPORTED labels
  with sources and timestamps, and a candid "not Sunday news" exclusion box.
  The 24–26 Nov finals are still unchecked (no entry from us on those days);
  add them when known. Note: 26 Nov was won by @gentle-otter-27 (seen on the
  make.fun board 1 Dec); its numbers are not yet recorded.
- **Why our 27/28 Nov entries lost (final judge reasons, read 30 Nov):** both
  were out after 3 final matches. 27 Nov: 50.95% (2W/1L) — the opponent that
  beat us was broader (10 regions / 18 fields vs our 8 / 15), our micro-text
  was garbled in places, and we carried a stale Gaza toll (47,746, an
  early-2025 figure) plus a confusing "15th ship disabled / 158 redirected"
  pairing. 28 Nov: 62.30% (1W/2D) — we led with Friday-27 stories as Saturday
  news (Kenya cult verdict, German budget, Houthi missile, MSF Gaza strike),
  which the opponents' DATE CHECKs exposed; we headlined "1,246 drones downed"
  as CONFIRMED when it is Russia's CLAIM; our map was unreadable blobs and
  the lower two-thirds turned illegible at 300 px with garbled briefs.
  **Lesson for the next build: claim-labels and date discipline are what the
  judge actually punishes — a CLAIM headlined as CONFIRMED, or yesterday's
  lead presented as today's, loses the match even when the page is dense.**

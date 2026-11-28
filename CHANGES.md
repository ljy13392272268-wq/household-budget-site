# Round 6 — the $12k crop, the unassigned $2,215.83, and the cover

Baseline: commit `1e3e286` (round 5). The sixth review-only pass
confirmed the entry is submittable as-is (P0 = 0, about 23/25 across the
five criteria) and re-verified every frozen number, but found one visible
rendering defect in the submitted screenshots plus four small polish
items. Junyan said to fix everything that was wrong, so this round does
all five: two P1s and three P2s, all small local changes.

## What changed

**The $12k label no longer loses its dollar sign** (P1-1, criterion 1).
At 390px the planner chart's "$12k" axis label started 5.3px left of the
SVG edge and read as "12k" in the phone screenshot — the only visible
rendering defect in the four submitted shots. The chart padding in
views-core.js went from left 40 to left 54, one line; the label now
starts inside the frame. The dashboard and reports charts shift right
by the same amount and do not overlap anything.

**The planner now says what is not yet assigned** (P1-2, criterion 2).
All three plan rows read "under plan", but the actuals only cover
$5,534.17 of $7,750.00 — $2,215.83 (28.6%) sits unassigned, and the
page never said so. The hint under the plan rows now reads "Actuals
cover $5,534.17 of $7,750.00 — $2,215.83 is not yet assigned. When
needs run past half, look at the big bills first." It carries
id="plan-actuals" and recalcPlan() rewrites it from the same income
and kinds whenever the income changes, so the figure stays live. No
seed or frozen number changed; it is one derived line of display text.
Note: the review's own verification example for this ("income 8000 →
$3,465.83") is wrong by $1,000 — 8000 − 5,534.17 is $2,465.83, and
that is the value this round verified against.

**The phone debts header reads cleanly** (P2-1, criterion 3). "Minimum
/ mo" became "Min / mo", so at 390px the header reads "APR MIN / MO"
with about 18px between the words instead of 8px. Table width
unchanged at 319.2px.

**The cover fills the contact-sheet slot** (P2-2, criteria 1, 4). The
1280x914 cover fitted to 672x480 inside the 768x480 slot, leaving
48px of white space on each side. The dashboard shot is 1280x800 now,
so it fills the slot exactly. The page is 897 tall and the last
envelope card ends at 792.7, so the last row ("$24.19 left") and all
four bars are still in frame; the footer drops out of frame, which the
review accepted. To keep the strip on one line, "under budget" became
"unspent" ("4 days left · $735.83 unspent").

**The 781–950px bill names stop truncating** (P2-3, criterion 3). The
phone-layout breakpoint moved from 780px to 900px, so at 820px the
bills list uses the phone layout and "MusicStream Due today" reads in
full instead of "MusicStream Due t…". 1280 and 390 are unaffected.

First load: 16,439 B gzip in round 5 → 16,545 B gzip this round
(+106 B: the P1-2 hint text in views-pages.js, loaded later by import,
grew that chunk 5,930 → 5,970 B, and the recalcPlan lines in main.js
grew the first-load chunk; whole app 72,474 → 72,946 B).

# Round 5 — the phone squeezes, the projection chart, and the contact sheet

Baseline: commit `bbe7fb2a` (round 4). A review-only pass over the round-4
site verified all seven round-4 items landed and re-checked every number —
no arithmetic error anywhere — but found the weak points were two squeezes
on a phone and the six-month projection's evidence and wording. It also
confirmed the first load is at its floor and should not be compressed
further. This round fixes exactly that, in small local changes only.

## What changed

**The contact sheet decides the screenshots** (criterion 1). RULES.txt
line 30 says the judge sees one JPEG contact sheet: the cover fitted inside
768 by 480, the other three in a row of smaller cells beneath it, never
enlarged. A 1280-tall page shrinks to a sliver there, and the debt table,
the simulator result and the twelve-month table all sat at the bottom of
their pages — so in the blind rounds they would have been invisible. The
reports and bills shots are 1280x800 viewport shots now, scrolled to the
twelve-month table and to the debt payoff section, so the tables sit in the
frame instead of at the bottom of a long page. Both pages are too short to
scroll their target to the very top (the reports page is 1313 tall, the
bills page 1638), so each frame keeps about 200px of the card above it;
the tables themselves are complete and fill most of the frame.

**Envelope names whole on a phone** (criteria 1, 3, 4). At 390px the
envelope name column was 27px wide and the four names read "H… / Utili… /
Dini… / Groc…". On a phone the name cell now spans two columns and the
"spent of limit" figure drops to its own line, so the names get about
180px back — Housing, Utilities, Dining out and Groceries all read in
full. Only the phone layout in style.css changed; the rows grow one line
each, about 60px over the four envelopes.

**The debts table fits on a phone** (criteria 1, 3). Round 4 fixed the
bills and projection tables and missed the debts table: its first column
was 54px and "Credit card — Maple Bank" wrapped to four lines. Its three
side columns narrow from 7em to 5.2em under 780px and the padding and type
step down one notch, so the names read in two lines inside 319px.

**The projection chart carries the balance** (criteria 2, 4). Six months of
identical income and spending bars said nothing; the thing that moves is
the balance, $3,751.32 to $11,428.74. barChartSVG now takes a single series
too — a list of balances draws one centred green bar per month — and the
planner passes the projected balances, with a BALANCE chip on the card
head. The y-axis step list gains 3000, so the $11,428.74 peak lands at the
$12k top; the dashboard and reports charts are untouched, still twelve
paired bars each. The card-note now says the projection is before the
$345 of monthly debt minimums, so the wording the old hint carried is
visible above the chart instead of cut off below the phone frame.

**No more double-counted free to spend** (criterion 2). Two of the three
unpaid bills — swim lessons $95 and MusicStream $9.99 — are already in the
47 ledger entries, so subtracting all $132.99 from the cash balance counted
them twice and the dashboard's $2,082.84 "free to spend" was $104.99 short
of the $2,187.83 it should have been. The dashboard no longer does the
subtraction: it reads "$132.99 in bills still unchecked". No ledger figure
moved — $2,215.83 and $132.99 are exactly as they were.

**Two record-keeping lines** (criterion 5). The README still called the
daily figure "safe-to-spend" after the UI renamed it "Budget left a day",
and the round-4 notes said the first load was "unchanged at 16,202" when
it is 16,306. Both now say the right thing. Two lines, no app bytes.

**Dead code out** (criterion 5). billStatus was imported but never called,
and dashboardView kept an unused planTotal local; both are gone, about
37B of gzip. The first load still grows a little — 16,306 to 16,439 bytes,
up 133 — because the single-series chart branch and the phone CSS add
more than the dead code saves. The review's own estimate was about 65B
for the chart alone; the rest is the two phone rules and the wording.

# Round 4 — the evidence shows, and the phone tables fit

Baseline: commit `88ce273` (round 3). A review-only pass over the round-3
site found it sound — the twelve-month and debt-simulator arithmetic all
re-check — but the weakest points were the evidence and the phone: the four
screenshots showed none of the debt lab, the six-month projection, or the
full twelve-month table, and two tables spilled past the edge at 390px.
This round fixes exactly that, in small local changes only.

## What changed

**Four new screenshots** (criteria 1, 2, 4). The set now covers the pages
the third round built: the dashboard whole page, the reports whole page
with the donut and all twelve months, the bills page with the goals, the
debt table and the simulator, and the planner on a phone. The gate caps
screenshots at four, 256 KiB each, long side 1280 — so the two tall desktop
pages are scaled to a 1280 long side, and the phone planner is shot in a
390×1280 viewport, scrolled so one frame holds the plan inputs, the three
rows, the whole projection chart and the six-row table; a full phone page
would have broken the 360px short-side floor. No app code changed for this.

**Bills table fits on a phone** (criteria 1, 3). The Due and Status columns
are one column now, "Due / status", using the billTag already used on the
dashboard; the table is four columns on desktop too. Cell padding, the
button and the column widths all step down one notch under 780px, so at
390px nothing is cut and the Mark paid button stays whole.

**Planner table and chart fit on a phone** (criteria 3, 4). The projection
table's padding and type step down one notch and its amount columns narrow
from 8em to 6em, so the longest balance reads in full. The chart's month
labels render near 10px on a phone instead of 6px, and the chart gets a
small gap above the table.

**The strip and the wording** (criteria 2, 4). On a phone the Debt cell
spans both columns instead of leaving half a row empty. The projection
table's "Saved" column is "Left over" now, and the hint says the balance is
before debt payments, because the projection does not subtract the $345 a
month of debt minimums. The dashboard's daily figure is "Budget left a day"
instead of "Safe to spend", because it divides the budget left by the days
left and does not subtract the unpaid bills. The bills line reads "still
unchecked" instead of "still to pay". None of the figures moved.

**A guard for an empty book** (criterion 1). Reports used to crash on an
empty ledger, because the biggest category and the biggest purchase had no
fallback; both now fall back to a plain "nothing yet" line.

The first load is 16,306 bytes, up 104 from 16,202 — the review judged it small
enough already, and nothing here was worth trading content for.

# Round 3 — twelve months, a debt lab, and a smaller first load

Baseline: commit `19e6ce9` (round 2). The blind rounds put this entry at 197th of
4,675 in round 1 and 1,576th of 5,723 in round 2, same score, and the sample of
entries ranked 51–100 in round 2 showed where the gap is: more months of history,
a debt tool, a forward view, a "safe to spend" figure, and a smaller first load.
This round closes all five, against the same five criteria in order.

## What changed

**Twelve months of history** (criteria 1, 2). The cash-flow record ran June to
November; it now runs December 2025 to November 2026, eleven past months plus the
live November, and the reports page has the twelve months as a table (income,
spent, left). November is still the lowest month, and the reports insight now
says so against the twelve-month average instead of against a single month.

**A debt payoff lab** (criteria 2, 3). Three balances as of 26 November 2026 —
credit card $2,600 at 24.9%, student loan $1,200 at 5.8%, car loan $6,200 at 7.2%,
$10,000 in all — with a simulator on the Bills &amp; Goals page: an extra amount
each month and two methods, avalanche (highest APR first) and snowball (smallest
balance first). Minimums are paid first, freed minimums roll into the next debt,
and the result gives the months to clear, the interest, the total paid, and the
order the debts clear in. With $100 extra a month the avalanche clears in 26
months for $1,186.96 of interest; the snowball takes the same 26 months but
$1,346.79. The dashboard carries the headline: debt $10,000, clear in 26 months.

**A safe-to-spend figure** (criteria 2, 3). The dashboard strip's fourth cell is
now the answer to "what can I spend today": $183.96 a day, from the $735.83 still
unspent in the budget over the 4 days left in November. It is computed from the
book, so it moves when a transaction is added.

**Six months ahead** (criterion 2). The planner page has a projection for
December 2026 to May 2027, from the twelve-month average: $7,775 a month coming
in, $6,239.51 going out, $1,535.49 saved, the balance carried on to $11,428.74
by May. Chart and table, both computed, not typed.

**A smaller first load** (criterion 5). The pages other than the dashboard now
load on demand: `views.js` is split into `views-core.js` (the shared pieces and
the dashboard) and `views-pages.js`, which the router fetches the first time
another page is opened; the donut code in `charts.js` loads the same way, only
on the reports page. The bar charts are inline SVG in the views, so no chart
library is needed on first load. The seed data is compact rows mapped to objects
once, which pays for the new history months and debts. Two round-1 "tried and
dropped" items come back, and the reason they do is that the data is no longer
fixed this round and the split is real: the browser genuinely fetches less on
the dashboard, not just a different accounting of the same bytes.

## Results

| | round 2 | round 3 |
| --- | --- | --- |
| first load, gzip-9 | 6 files, 17,879 B | **5 files, 16,202 B** |
| whole app | 7 files, 62,543 B | 8 files, 71,145 B |
| dossier text | 63,363 B | 72,090 B (cap 163,840) |
| dossier.json | 708,452 B | 590,541 B |

- `MAKEFUN_OUTPUT_DIR=out node main.ts` → exit 0 both runs, byte-identical:
  `sha256 f5562f008793cfb2ca5307669766bbabf02e00eb7a6b416304843e4850fc7986`.
- `URLs in the source: 0`. No script, style, font, image or frame comes from anywhere
  but `app/`.
- Playwright checks pass in a fresh Chrome against the real site: all six pages
  load with zero console errors and zero failed requests, the debt simulator
  recomputes on input and on method change (avalanche $100 extra: 26 months,
  $1,186.96 interest; $200 extra: 20 months, $863.50; snowball $200 extra:
  21 months, $1,004.57), and the screenshots are clean at 1280×800 and 390×844.
- Screenshots: four JPEGs, 118,416 / 104,857 / 109,233 / 54,132 bytes; 1280×800 three
  times and 390×844 once.
- The book is untouched: 7,750.00 in, 5,534.17 out, 2,215.83 left, 1,200.00 saved
  (15.5%), plan 6,270.00, unpaid 132.99, 47 entries.

## Tried and dropped

- **A separate monthly table on the dashboard.** The twelve months already show
  in the cash-flow chart; a second table would push the cover past the 800px
  fold. The table lives on the reports page instead.
- **Reaching the 5.3 KiB first load the fastest entries claim.** That would need
  the ledger data itself rewritten, not just the code around it, and the book is
  frozen. The split gets the first load to 16.2 KiB with three new features in it.

# Round 2 — the cover reads at a glance, and the reports add up

Baseline: commit `54934ea` (round 1). Judged against the five criteria in order:
a working site in screenshots, useful content, easy to use, look and originality,
speed and structure.

The judge sees one contact sheet: this entry's cover at 768×480 and the other three
shots in row beneath it, each about 256×160. That is the constraint round 2 works
against — a figure has to survive a 0.6 scale on the cover and a 0.2 scale in the
row. Round 1 left two things that did not: the dashboard's envelope list was six
rows of 11–14px type in two columns (about 7px in the sheet, i.e. grey texture),
and the reports donut totalled $2,484 next to a ledger that says $5,534.17 out,
with only a one-line note explaining the difference.

## What changed

**The dashboard's bottom card is four envelopes with room to read** (criteria 1, 3).
Six rows in two columns became four rows in one column: name at 0.98rem instead of
0.85, figures at 0.92/0.9 instead of 0.8/0.74, a 10px bar instead of 8. The four are
the *closest to their limit*, sorted by dollars remaining, so the card is a decision
("these four are about to run out") rather than a slice of a list. The "4 of 11
within $25" count moved from a caption line into a chip inside the heading, which
also removed a line of height: the card now closes at 793px, 7px above the 800px
fold, so the cover ends on a finished card instead of a clipped footer rule.

**The reports page shows the arithmetic that produces the donut** (criteria 1, 2).
Above the ring, a four-cell strip: `ALL OUT $5,534.17` − `LESS RENT $1,850.00` −
`LESS SAVINGS $1,200.00` = `EQUALS EVERYDAY $2,484.17`, the last cell tinted green,
and the donut's centre now reads `$2,484.17` in the same money format. The card is
titled "Everyday spending by category" and the ring is a drill-down of the month's
total instead of a second, unexplained total. Every cell is computed from the book.

**The page closes inside 800px** (criterion 4). `.site-footer` and `.page` lost
about 40px of padding; the reports page now ends with a whole footer inside the
frame instead of a line of footer text sliced by the bottom edge, and the planner
page has that much more room under it.

**Bytes paid for by dead weight** (criterion 5). The seed's `payday` and `note`
fields were never read by any view — removed. Two form hints that restated what the
form does ("Every total, bar and chart moves with it", "It joins the grid…") — cut.
`reportsView` carried an unused `day`. The donut's centre figure now goes through
the same `money()` as every other figure instead of its own rounding.

## Results

| | round 1 | round 2 |
| --- | --- | --- |
| first load, gzip-9 | 6 files, 17,894 B | **6 files, 17,879 B** |
| whole app | 7 files, 61,976 B | 7 files, 62,543 B |
| dossier text | 62,796 B | 63,363 B (cap 163,840) |
| dossier.json | 610,437 B | 708,452 B |

- `MAKEFUN_OUTPUT_DIR=out node main.ts` → exit 0 both runs, byte-identical:
  `sha256 5674eca37923499181e894e2295ec1cfa21208a0742a1034aeda4d03b341e1ec`.
- `URLs in the source: 0`. No script, style, font, image or frame comes from anywhere
  but `app/`.
- 90 checks pass in a fresh Chrome against the real site: all six pages at 1280×800
  and 390×844 with `scrollWidth == clientWidth`, one active nav link, every canvas
  actually painted, zero console messages, and every control — add and delete a
  transaction, filter and search the ledger, save a limit, add an envelope, mark a
  bill paid and unpaid, contribute to a goal, recalculate the planner, reload to see
  the change persisted, reset to the seed.
- The kit's own `check`, run on the baseline commit and on this worktree, prints the
  same rows both times: 4 passed (`competition_open`, `snapshot`, `license_osi`,
  `entrypoint`), 1 failed — `transcripts_present`, because this working copy has no
  transcript bundle — and 15 skipped. Round 1's 14/0 was those same rows plus the
  transcript checks, which only run with the bundle; nothing on the repository side
  regressed.
- Screenshots re-rendered from this commit in headless Chromium 146 at dpr 1:
  1280×800 ×3 and 390×844 ×1, 143,082 / 138,132 / 132,313 / 68,402 bytes.
- The book is untouched: 7,750.00 in, 5,534.17 out, 2,215.83 left, 1,200.00 saved
  (15.5%), plan 6,270.00, unpaid 132.99, 47 entries, day 26 of 30.

## Tried and dropped

- **The seed as tuples.** `['2026-11-01', 'November rent…', 'housing', 1850, 'expense']`
  saves 2,254 raw bytes over the object form — and 41 bytes gzipped, because gzip-9
  has already collapsed the repeated keys. Not worth the loss of readable data, and
  a useful reminder that on this metric only *unique* text is expensive.
- **Growing the reports page to push its footer out of frame** (taller cash-flow
  chart, larger donut). The donut card sets the row's height, so a taller chart only
  moves white space from the bottom of one card to the other; a larger donut makes
  the shorter card emptier still. Tightening the footer was the honest fix.
- **A muted subtitle on the card-head line.** `.card-head` is `space-between`, so a
  third child floated in the middle of the header. A chip inside the heading reads
  as a badge on the title and costs less.
- **Shrinking the donut to balance the two report cards.** It levels the bottoms and
  shrinks the page's marquee chart for no content gain.

---

# Round 1 — the first screen, and the bytes to pay for it

Baseline: commit `c37ec68`. Everything below is measured against the five criteria in
order: a complete working budget site, useful content, easy to use, looks and reads
well, small and plainly built.

## What changed

**The dashboard is one statement band, not a hero plus four stat cards** (criteria 1,
3, 4). The old first screen spent 160px on a title and a single number, repeated the
same four figures in cards underneath, and cut two cards in half at the 800px fold.
It is now a deep green band — month and day of the month, household, **$2,215.83 left
to spend**, `$132.99 still to pay → $2,082.84 free`, and a four-cell strip (money in /
money out / saved / budget used) — then cash flow and bills, then envelope watch in
two columns. At 1280×800 the last card closes at 742px: nothing is cut.

**Bills you can act on, on the dashboard** (1, 2). Every unpaid bill carries its due
date and state — `Nov 25 · overdue`, `Due today` — and a Mark paid button that moves
the free-to-spend figure, the saved total and every other page. The "today" that
decides overdue is read from the newest entry in the book, not a hard-coded date.

**Envelopes read as one line each** (3, 4). Dot in the category's own colour, name,
`spent of limit`, `left` or `over`, then the bar under the line. All twelve fit on the
budget page as three-column cards, each with its limit input and Save.

**Reports that say something** (2, 4). The donut sets rent and savings aside and lists
ten categories in two columns; the value axis snaps to $2,000 steps so the labels read
`$0 $2k $4k $6k $8k`; three computed takeaways replace the list of six, and needs are
measured against take-home pay (`48%`, inside the rule's 50%) so the figure lines up
with the planner instead of contradicting it.

**Phone layout** (3). The nav is a 3×2 grid instead of a scrolling strip that clipped
*Bills*; the band packs two cells per row; the ledger drops its category column, keeps
the coloured dot beside the description, and all six pages sit at 390px with no
horizontal scroll.

**Fewer files, one job each** (5). `data.js` folded into `store.js` — the household's
seed, live state and sums in one model file — so the first load is six files instead
of seven. `charts.js` (drawing), `views.js` (pages), `main.js` (routing and wiring)
keep their jobs. `style.css` was rewritten around one vocabulary (`board`, `card`,
`row`, `env`, `bill-row`, `bar`) and the rules the old dashboard left behind are gone.

## Results

| | before | after |
| --- | --- | --- |
| first load, gzip-9 | 7 files, 18,185 B | **6 files, 17,894 B** |
| whole app | 8 files, 59,665 B | 7 files, 61,976 B |
| dossier text | 60,573 B | 62,796 B (cap 163,840) |

- `MAKEFUN_OUTPUT_DIR=out node main.ts` → exit 0; two runs are byte-identical
  (`sha256 33ee543d0f7b30051a1c39e3f46589ddf6fa8467b207d23f583f3402d85adc0c`).
- `URLs in the source: 0`. No font, image, script or style comes from anywhere but `app/`.
- 34 Playwright checks pass — add, delete, filter, search, save a limit, add an envelope,
  mark paid and unpaid, contribute to a goal, planner recalc, persistence, reset — with
  zero console errors and `scrollWidth == 390` on every page.
- Screenshots: four JPEGs, 120,212 / 118,185 / 111,648 / 58,812 bytes; 1280×800 three
  times and 390×844 once.
- The book is untouched: 7,750.00 in, 5,534.17 out, 2,215.83 left, 1,200.00 saved
  (15.5%), plan 6,270.00, unpaid 132.99, 47 entries.

## Tried and dropped

- **Lazy `import()` for the report charts.** It moves bytes off the Totals line without
  making the site smaller. A dodge, not a saving.
- **One bundled JS file.** About 1.2 kB gzipped, but it collapses the file-per-job split
  the rubric asks for.
- **2× device pixel ratio for the phone shot.** 780×1,688 breaks the 1,280 long-edge cap.
- **`TRANSACTIONS` as tuple rows.** Around 350 B gzipped, but it changes the shape of the
  data, and the data is fixed this round.

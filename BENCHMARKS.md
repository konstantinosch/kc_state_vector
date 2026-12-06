# Following the scroll: queries, continuation state and the cost of remembering

This report brings the engine, same-result, larger-quota and memory studies
into one reading path. All four used fixed synthetic data on local VMs, and
their scopes remain separate. The memory study stopped at its four-hour guard
and remains incomplete.

We started with a practical question. If a feed has several overlapping stages,
can we keep scrolling through it without repeating results, skipping results,
or rebuilding the whole answer on every request?

That question gradually became three. First, does the composition return the
right records? Then, how does it compare with other ways to return the same
pages? Finally, when many people have their own scrolls, where does the state
go, and what happens if it disappears?

The experiments answered different parts. Reading them together is useful,
provided we do not turn different workloads and units into one league table.

| Study | What was compared | What it can tell us | Boundary |
| --- | --- | --- | --- |
| [Engine and plan study](#engine-and-plan-study); [full detail in Appendix B](#appendix-b-original-engine-study-detail) | The vector on plain, reservation and grouped feeds; raw keyset/OFFSET as separate reference points; joined, flat and search layouts | Fixed-data correctness, exclusion retirement and query-plan behavior | Raw lists return different results; unstable timings establish no winner |
| [Same-result study (SR1)](#same-result-study-sr1); [full timings in Appendix A2](#a2-same-result-study-6040) | Four method families in five configurations, returning the same grouped pages | Query work, compact continuation state and observed cumulative timings | One synthetic shape, 60/40 quotas, ten pages; not a universal ranking |
| [Larger-quota follow-up (Q1)](#larger-quota-follow-up-q1); [full timings in Appendix A3](#a3-larger-quota-study-q1-600400) | Five configurations returning the same 600/400 grouped prefix | A counterexample to the SR1 speed ordering, plus state at longer priority stages | Same base data, changed quota/controller work, direct eligibility only; separate sessions |
| [Memory and ownership study](#memory-and-ownership-study); [state detail in chapter 5](#signed-continuations-in-the-memory-study) | Five implementations across query/visibility contexts, with 60/40 and 600/400 quotas | Signed token size, retained logical state, sharing and state-loss behavior | No timing comparison; isolated and ownership checks complete, M5 cohorts incomplete |

### A short route through the story

The useful question is what each approach asks you to pay for the same scroll.
Start with [correctness](#3-correctness-comes-before-the-stopwatch): checked
sequences and retries matched, but the memory attempt stopped before all vector
cohorts completed. That distinction stays with the results.

For [speed and query work](#4-query-work-and-speed-the-plan-still-does-the-work),
the vector led at the reported PostgreSQL depths in the 60/40 comparison.
At 600/400 it still led on PostgreSQL page 1, but bounded-winner M1 was lower at
the later sampled early depths; prepared M3 also crossed below the vector.
These are observed medians from different controllers and separate studies,
not an isolated measurement of a quota change.

For [state size](#5-state-why-6297-37335-and-438589-bytes-can-all-be-right),
client-held does not mean cheap: the larger-quota memory vector's page-10
signed token had a 438,589 B median, despite zero retained session-vector
charge. For [state loss](#6-losing-state-a-small-token-can-have-a-dependency-behind-it),
an authoritative session and a rebuildable cache have different obligations.

The [trade-off summary](#7-what-each-approach-bought-and-what-it-cost) brings
these costs together. Keep the [limits](#9-the-limits-that-travel-with-the-story)
alongside it: fixed synthetic data, local VMs, no concurrent-load result,
and an incomplete vector cohort. [Appendix A](#appendix-a-full-timing-tables) retains the full timing tables;
[Appendix B](#appendix-b-original-engine-study-detail) keeps the original
engine-study detail and token examples.

## 1. One vocabulary, with room for implementation differences

A **stage** is one ordered part of the feed. A **quota** limits how many
results it contributes. The **sweeper** is the final stage that picks up eligible
results left over. A **continuation** tells the next request where to resume.
It may contain the state itself or a handle for state held elsewhere.

An **exclusion** represents something already covered that another scan could
still return. It can retire once no remaining scan can reach it. A
**reservation** holds something for a later stage before that stage runs.
Those are different jobs: one remembers selections; the other assigns priority.
Neither safe retirement nor client-held placement guarantees a small token.

**Store charge** is the memory study's logical serialized accounting for
retained state, including charged metadata. It is not process RAM. Coordination
bookkeeping is counted separately.

The method names need a little care. A family name does not mean every study
used identical SQL, controllers or storage formats.

| Name used here | Where you'll see it | Meaning and implementation boundary |
| --- | --- | --- |
| Vector | `Vector, batch 4` / `Vector, batch 50` in SR1 tables; `M5-b4` / `M5-b50` in Q1 tables; `M5-b50` in memory tables; `pattern` in Appendix B | The state-vector composition. Batch 4/50 is candidate-fetch size, not page size. All reported variants here use explicit record-ID coverage; adapters and token envelopes differ across studies. |
| Query-based bounded winners | `Window` / `Head check` in SR1 tables; `M1` / `M2` in Q1 and memory tables | Same-result Window uses SQL window functions; Head check asks whether a member is the newest eligible one. The memory study's M1 uses join/head selection and lazy bounded priority preparation. The labels identify related approaches, not unchanged code. |
| Session-prepared lists | `Prepared list` in SR1 tables; `M3` in Q1 and memory tables | Prepare priority selections on first use and retain session state. The SR1 and Q1 JSON revision/replay stores and the memory study's compact-array/checkpoint store are different implementations. |
| Shared prepared-list cache | `SP` in memory tables | Share compatible priority lists while the client carries an independently resumable position. It is included in the memory comparisons below, not in the original same-result timing table. |
| Raw-list reference points | `keyset` / `OFFSET` in Appendix B | Return ordinary ordered records. They do not implement these staged, grouped results. |

M1, M2 and the vector can all hold continuation state on the client. Prepared
does not necessarily mean server-held, and server-held does not necessarily
mean a whole feed was prepared. In the memory implementation, session-prepared
and shared-cache methods enter priority stages lazily; their sweepers still
query the source. We did not make competitors prepare unrequested sessions.

## 2. What the feeds asked each method to do

### Engine and plan study

The first study scaled three feeds to 100k, 1M and 10M records. Their two
priority quotas stayed at 60 and 40, followed by the sweeper. Reservations
began with 200 claims. The grouped shape had two adjacent members per group
and 200 partially reserved groups. Joined SQL, flat covering-index SQL and
denormalized search representations were tested where specified.

This gives a useful scale test, but also a limit: a large database is not
automatically a large continuation. The two early stages select only 100
results, covering up to 200 records in that grouped shape. After page 2,
most of the walk is the sweeper.

### Same-result study (SR1)

The same-result study (SR1) asked a harder comparison question on 1M records in
100k groups. In the first stage, a group is represented by its newest visible
flagged record, which may differ from its newest visible record. The second
stage selects labelled groups after removing first-stage winners, before
applying its quota. The last stage returns remaining groups. A page contains
50 groups, each with its representative ID and visible member IDs. Ten pages
return 60 + 40 + 400 groups, with no group repeated.

Visible records in SR1 belong to scopes A or B. Scans use descending
`(sort_key, record_id)` order, with numeric record ID as the tie-breaker.
The second and final stages represent each group by its newest visible record;
the first stage instead uses its newest visible flagged record. Every result
includes all visible member IDs of that group.

Both direct eligibility, using a table of flagged records, and a normalized
form requiring a join through record attributes were tested.

### Larger-quota follow-up (Q1)

The larger-quota follow-up (Q1) reused the SR1 data and staged, grouped
selection rules with 600/400 quotas and adapted controllers, through page 30.
It used direct eligibility only.

### Memory and ownership study

The memory study varied query and visibility contexts and used both quota
plans. Its 508-job schedule contains 249 ten-page jobs for
each quota plan plus ten additional 30-page transition jobs at 600/400.
Repeated contexts are deliberate so that sharing has a fair opportunity.

**Scope of all four studies.** These are synthetic, fixed-data contracts. Presentation
hydration is excluded; member-ID lookups are part of selection where required.
The early-page sample is a useful reading depth, not measured user analytics.
The studies do not establish behavior under live writes or access changes.

## 3. Correctness comes before the stopwatch

The engine study matched the reference results in all 34 tested cells. Of
those, 23 covered whole feeds at 100k/1M, including exhaustion; 11 checked
prefixes through page 500 at 10M. Elasticsearch contributed one grouped
100k compatibility cell, not a fourth full performance track.

There is an important reservation gap. In the checked large-dataset results,
holding claims back did not change the returned sequence. The smaller
correctness fixtures supplied the distinguishing cases: holding back changed
12 of 33 tests; switching unused claims from release to omit changed six,
including three outside those twelve. That is fifteen distinct affected tests,
not fifteen examples of holding back. Seven of the twelve holding-back cases
split a group between results. All four engines passed all 33 fixtures.

The same-result study checked all 20 cells: five configurations, two engines
and two eligibility forms. Every ten-page sequence matched a separately
written reference, and an independent correctness rerun matched too. The
vector used its existing pager unchanged, with source, member-lookup and
output adapters. That is evidence of reuse, not a measurement of development
effort or maintenance cost.

Q1 extended same-result correctness to 30 pages in all ten direct-eligibility
configurations, with retries and an independent correctness rerun before
measurement. Its measurement statistics were independently recomputed.

The memory attempt completed all 2,540 isolated traversals and all 72
ownership cases. It also completed three session-prepared cohorts and three
shared-cache cohorts. It then hit its one four-hour guard during the first
vector cohort. No guard was relaxed and no retry extended the study.

Its log contains 125,973 outcomes: 125,949 PASS and 24 expected STATE_LOST.
There are 62,986 matching original/retry pairs and one successful original
whose retry never produced a completed outcome. That last call is not a
verified pair. The stop occurred on page 7 of the 389th admitted vector chain
in seed 1; six pages of that chain have complete paired records. The rest of
that cohort and vector seeds 2/3 are unfinished.

**Correctness limit.** No recorded oracle or retry mismatch was found in the
memory prefix. Independent review rehashed and recounted the evidence; it
did not execute a fresh oracle. A verified stopped prefix is useful evidence,
but it does not make the overall memory packet pass.

## 4. Query work and speed: the plan still does the work

### The first lesson was in the execution plan

One early MySQL grouped query sent about 3.36 million rows into a sort. A
records-first priority query removed that sort. Its ordered scan emitted
161 rows. These are counts at different operators, so dividing them would
not produce an honest work-reduction ratio.

The [full 10M joined table](#a1-engine-study-10m-joined-plan-example) preserves
the recorded individual-page times, ranges and instability markers. The saved
plans support the sort-removal finding, but do not isolate how much elapsed
time it saved. Pages 3–10 use unchanged SQL, yet their session timings also
differ. "No supported winner" does not mean similar times: these separate,
unstable sessions cannot establish a winner or a causal speedup.

A second MySQL amendment made the cursor an index range start rather than a
residual filter. The checked form was `k < x OR (k = x AND id < y)`. Its 90
pre-timing range checks emitted 50–53 rows for LIMIT 50. The original deep
numbers therefore measured a cursor-form problem, not an unavoidable cost of
scrolling farther. An efficient-looking keyset expression still needs a plan
check at the actual depth and selectivity.

All selected timing blocks in that study were unstable under the declared
10% range-to-median rule. At short durations, small absolute jitter can trip
that rule; unstable does not mean incorrect. Search also showed an unexplained
gap between shallow and deep sessions. We cannot splice those observations
into a continuous depth curve or rank engines from them.

Raw keyset and OFFSET remain separate reference points in the source report.
Whichever time is lower, they do not produce the vector's result contract
and cannot measure its extra-feature cost. OpenSearch OFFSET was also limited
by its saved 10,000-row result window; page 500 was unsupported. The
same-result study (SR1) below addresses a comparison the engine study did not make.

### Same-result work: fewer returned rows is not the whole cost

The next table counts work over ten pages in the 60/40 same-result fixture.
Selection and member columns count SQL statements, not network round trips.
Returned candidates are application-visible rows, not engine rows examined.
The state column is compact JSON, unsigned and without a transport envelope;
it does not measure physical RAM.

| Method | SQL requests: selection + member | Returned candidates | Peak continuation |
| --- | ---: | ---: | --- |
| Window | 10 + 10 | 508 | 768 B |
| Head check | 10 + 10 | 508 | 768 B |
| Prepared list | 41 + 10 | 2,050 | 156 B handle; 102,120 B of server state at page 10 |
| Vector, batch 4 | 225 + 225 | 900 | 37,335 B |
| Vector, batch 50 | 46 + 46 | 2,300 | 37,335 B |

The vector's queries are bounded, but there can be many of them. Batch 50
reduces statement count substantially relative to batch 4 in this fixture.
Conversely, one statement can do a lot of work: MySQL's first normalized vector
query produced 89,946 qualifying records before its small limit. PostgreSQL
used short ordered scans for that query. The batch-size decision and the
engine plan both matter.

The original MySQL normalized head-check query also hit a 120-second request
limit. A reviewed same-result rewrite completed. Its first priority query
still took 7,176 ms in a captured diagnostic run; that is one diagnostic query,
not an N=5 timing median. Keeping the failed version and the remaining work
visible matters just as much as keeping the successful measurements.

### Same-result timings: cumulative cost from the first request

This compact view shows **observed cumulative page-selection medians in
milliseconds**, through pages 1, 3 and 10, over five fresh scrolls (N=5).
It includes every tested configuration, both engines and both eligibility
forms. These are already whole-millisecond values in the source report.
`U` retains the source flag for spread above 10%; it is not recalculated
from the displayed medians. [The full tables](#a2-same-result-study-6040)
retain every minimum and maximum.

The times include SQL, member lookup, controller work, continuation encoding
and per-statement logging. Logging affects methods with more statements
differently; its contribution was not measured. At most one replacement block
was allowed per cell. Nineteen of twenty cells needed one; the protocol-selected
replacement was used even when slower. Seven of 80 cumulative checkpoints
(pages 1/3/5/10) and 104 of 200 individual pages remained unstable. Page 5 and
depth-weighted statistics exist but are omitted from this published view.

| Engine | Form | Method | Through page 1 (ms) | Through page 3 (ms) | Through page 10 (ms) |
| --- | --- | --- | ---: | ---: | ---: |
| PostgreSQL | direct | Window | 194 | 992 | 4,257 |
| PostgreSQL | direct | Head check | 1,373 | 1,386 | 1,438 |
| PostgreSQL | direct | Prepared list | 1,354 | 1,370 | 1,502 |
| PostgreSQL | direct | Vector, batch 4 | 55 U | 252 U | 875 |
| PostgreSQL | direct | Vector, batch 50 | 22 | 160 | 637 |
| PostgreSQL | normalized | Window | 198 | 948 | 4,062 |
| PostgreSQL | normalized | Head check | 3,324 | 3,338 | 3,391 |
| PostgreSQL | normalized | Prepared list | 3,345 | 3,362 | 3,507 |
| PostgreSQL | normalized | Vector, batch 4 | 59 | 258 U | 860 U |
| PostgreSQL | normalized | Vector, batch 50 | 26 | 176 | 662 |
| MySQL | direct | Window | 404 | 4,989 | 21,162 |
| MySQL | direct | Head check | 4,126 | 10,553 | 10,686 |
| MySQL | direct | Prepared list | 3,899 | 10,050 | 10,223 |
| MySQL | direct | Vector, batch 4 | 5,327 U | 20,484 | 23,576 |
| MySQL | direct | Vector, batch 50 | 629 | 4,149 | 5,166 |
| MySQL | normalized | Window | 525 U | 5,035 | 21,002 |
| MySQL | normalized | Head check | 6,260 | 12,681 | 12,815 |
| MySQL | normalized | Prepared list | 6,244 | 12,847 | 13,035 |
| MySQL | normalized | Vector, batch 4 | 7,403 | 23,369 | 26,598 |
| MySQL | normalized | Vector, batch 50 | 918 | 4,703 | 5,744 |

The vector (batch 50) has the lowest observed cumulative medians at all three
reported depths on PostgreSQL. MySQL changes the story: Window is lowest at
page 1, the vector (batch 50) at pages 3 and 10, while the vector (batch 4)
is highest at all three depths in both forms. These are observations among the tested
configurations, not a promise about another query or engine.

### The counterexample: when prepared work pays off

The larger-quota follow-up, Q1, supplies a useful counterexample. It is a
completed, independently reviewed measurement study. It used the unchanged 1M-record same-result data, direct eligibility,
600/400 quotas and five configurations on both engines, through page 30.
That is a 1,500-result prefix, not exhaustion.

M1/M2 here prepare bounded priority winners on stage entry and carry the
remaining selections client-side. M3 retains prepared selections and replay
state on the server. These controllers differ from the original same-result study's
per-page Window/Head check implementation. The vector pager remains the same;
its earlier-stage overlap now lasts much longer.

This compact view shows **observed cumulative page-selection medians in
milliseconds**, through pages 1, 3, 5 and 10, over five fresh chains (N=5).
It retains all five configurations on both engines. Q1 values are rounded to
whole milliseconds here; `U` is copied from the original unrounded spread
above 10%, not recomputed after rounding. All ten cells selected their one
replacement block under the protocol, even if slower.

The [full early table](#a3-larger-quota-study-q1-600400) keeps the original
precision and ranges. Depths 20/30 are separate
[headroom results](#q1-headroom-pages-20-and-30), not omitted measurements.

| Engine | Method | Through page 1 (ms) | Through page 3 (ms) | Through page 5 (ms) | Through page 10 (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| PostgreSQL | M1 | 182 | 195 | 206 | 233 |
| PostgreSQL | M2 | 1,363 | 1,375 | 1,385 | 1,410 |
| PostgreSQL | M3 | 1,351 | 1,366 | 1,402 U | 1,435 U |
| PostgreSQL | M5-b4 | 51 U | 329 | 787 | 2,643 U |
| PostgreSQL | M5-b50 | 23 U | 203 | 538 U | 1,969 U |
| MySQL | M1 | 400 U | 416 U | 429 U | 461 U |
| MySQL | M2 | 3,949 | 3,965 | 3,977 | 4,011 |
| MySQL | M3 | 3,877 | 3,917 | 3,932 | 3,975 |
| MySQL | M5-b4 | 5,251 | 17,059 | 28,654 | 55,891 |
| MySQL | M5-b50 | 616 | 2,562 | 4,652 | 9,920 |

On PostgreSQL, the vector (batch 50) has the lowest observed median at page 1.
By page 3, M1 is lower; by page 10, M1, M2 and M3 are all lower. On MySQL,
M1 is lower at every early depth shown. The vector is still below M3 at
page 3, but M3 is lower by page 5 and page 10. The prepared methods have paid
a stage-entry cost that can be reused on following pages.

The deeper headroom sample reaches the end of the second priority stage and
the sweeper. Through page 30, observed cumulative medians (N=5, rounded to
whole milliseconds) are 12,780 ms for the vector (batch 50) against 1,568 ms for
bounded-winner M2 on PostgreSQL, and 41,283 ms against 10,379 ms for
session-prepared M3 on MySQL. These four checkpoints have no U flag; the
[full table](#q1-headroom-pages-20-and-30) retains every method, range and flag.
These are headroom depths, not measured typical user behavior.
The wide MySQL M1 page-30 range includes a recorded single-statement outlier
of unknown cause. It was retained, not discarded; it does not establish that
the whole method always behaves that way.

This explains why SR1's favorable observations and Q1's losses can coexist.
The quota and controller choices change how much is prepared, how long it
can be reused, which stages a given page visits, and how much explicit
coverage remains. Only page 1's full result matches the original 60/40
study; even there preparation work differs. Separate sessions and the same
per-statement instrumentation add further differences. These experiments
observe the resulting trade-off; they do not isolate a causal quota penalty
or justify ratios between the two studies.

**Speed limits.** Each timing table belongs to its own fixture, continuation
implementation, depth and instrumentation. Do not combine a favorable time
from one with a favorable state figure from another. The memory instrumentation
is not a new speed test. Five repetitions support the reported medians and
ranges, not production p95/p99 latency. All timings are local-VM observations,
with separate sessions and unresolved guest clock warnings in the same-result
study; no WAN or concurrent-client speed claim follows.

## 5. State: why 6,297, 37,335 and 438,589 bytes can all be right

Those three numbers look contradictory until we ask what was counted. A
maximum unsigned token in one small-quota shape is not the same statistic
as a median signed continuation in a larger-quota, differently grouped feed.

| Figure | Study and position | What was measured | What changed |
| --- | --- | --- | --- |
| 6,297 B | Engine study, grouped 10M, page 2 | Largest unsigned JSON output token among measured pages | 60/40 quotas, two adjacent members per group, at most 200 earlier covered records |
| 37,335 B | Same-result study, page 2 | Peak compact JSON vector state, before signing or a transport envelope | 60/40 quotas, 1M records in 100k groups, a different grouped contract and token layout |
| 438,589 B | Memory study, page 10, 600/400 | Median signed vector token over 259 scheduled samples | Larger quotas, varied query/visibility contexts, a signed envelope and this implementation's explicit-ID state |

We have not run a controlled decomposition that assigns a fraction of the
difference to each cause. In particular, it would be wrong to say signing
alone explains the increase, or to describe a peak-to-median ratio across
these studies as a scaling law.

The first study does show retirement clearly. In the 10M plain and reservation
examples, exclusions fall from 100 to zero by page 10. The grouped example
falls from 200 to 82 by page 5 and stays at 82 through page 10. On those pages,
80 IDs belong to 40 earlier-selected groups still ahead of the final scan;
two belong to the group it is crossing. Retirement follows reachability, not
just elapsed pages. In the same-result study, vector state falls from its
37,335 B peak to 18,873 B at page 10.

### Signed continuations in the memory study

Here the token figures include signing. M1/M2 are the memory study's
client-held bounded-winner implementations, M3 is session-prepared, SP is the shared cache,
and M5-b50 is the vector. The Store column uses the logical charge defined in
chapter 1, not physical RAM; coordination bookkeeping remains separate. A token is sent back on the
next continuation request; its size is not the whole response or total
traversal traffic.

The following are nearest-rank medians, with 249 samples per method at 60/40
and 259 at 600/400. No production scroll-depth weighting is applied.

| Quotas | Approach | Page 1 token (B) | Page 3 token (B) | Page 10 token (B) | Page 10 Store charge (B) |
| --- | --- | ---: | ---: | ---: | ---: |
| 60/40 | M1 / M2 | 1,419 | 1,372 | 1,372 | 0 |
| 60/40 | M3 | 529 | 529 | 531 | 7,066 |
| 60/40 | SP | 412 | 431 | 431 | 2,810 |
| 60/40 | M5-b50 | 44,604 | 67,199 | 53,492 | 0 |
| 600/400 | M1 / M2 | 26,396 | 22,557 | 9,125 | 0 |
| 600/400 | M3 | 532 | 532 | 533 | 18,945 |
| 600/400 | SP | 415 | 416 | 416 | 14,605 |
| 600/400 | M5-b50 | 44,579 | 130,240 | 438,589 | 0 |

The vector's larger tokens are a real disadvantage in this comparison. At
600/400 page 10, its median is 438,589 B, p95 463,735 B and maximum 475,139 B.
M1/M2 also keep no per-session continuation state on the server, with a much
smaller median token of 9,125 B there. Stateless servers are not a vector-only
benefit.

Only ten scheduled 600/400 traversals per method continue beyond page 10.
These transition/headroom cases must stay separate from the broader early
sample. Each cell below is median **token bytes / Store-charge bytes**.

| Page | M1 / M2 (B / B) | M3 (B / B) | SP (B / B) | M5-b50 (B / B) |
| --- | ---: | ---: | ---: | ---: |
| 12 | 5,285 / 0 | 533 / 19,775 | 413 / 14,605 | 517,215 / 0 |
| 13 | 21,855 / 0 | 533 / 29,812 | 415 / 24,410 | 527,833 / 0 |
| 20 | 8,425 / 0 | 533 / 32,720 | 413 / 24,410 | 603,324 / 0 |
| 21 | 8,445 / 0 | 533 / 33,149 | 433 / 24,410 | 607,653 / 0 |
| 30 | 8,445 / 0 | 533 / 37,008 | 432 / 24,410 | 598,280 / 0 |

### Why the prepared-list figures also differ

The same-result Prepared list holds **102,120 B** of logical serialized server
state at page 10. That implementation retains revisions and replay responses
in its JSON accounting. The memory M3 instead stores compact int64 arrays of
prepared row triples and seen groups, plus revision checkpoints and Store
metadata. Its page-10 median charge is **7,066 B** at 60/40 and **18,945 B**
at 600/400.

Q1 supplies another distinct point: its compact-JSON vector is 297,704 B
at page 10 and peaks at 421,961 B at page 20. Its session-prepared JSON state
is 282,998 B at page 10 and 1,047,865 B at page 30, with a 156 B handle.
Those use Q1's JSON revision/replay accounting, not the memory study's Store charge.
For server-held or hybrid placement when a token grows, see
[Placement and evidence](./README.md#placement-and-evidence).

These are different implementations and accounting contracts. The latter
numbers are not a measured optimization ratio against 102,120 B. The data,
contexts and retry representation also differ. Neither figure is the RAM
occupied by a database server or a Python process.

### Keeping a collection of scrolls alive

The memory study completed three sequential-admission cohorts for M3 and three
for SP. Each admitted 508 chains in a fixed shuffled order with a fresh
256 MiB logical Store budget. Previously admitted state remained available;
this was not a concurrent-load test. Real 900-second expiry rules stayed on.

| Approach | Complete cohorts | Peak Store charge across cohorts (B) | Resident entries at cohort end | End-of-cohort revisit sample |
| --- | ---: | ---: | --- | --- |
| M3 | 3 | 6,853,311–6,853,363 | 508 sessions plus 508 registry entries | All 16 per cohort succeeded, with retries |
| SP | 3 | 4,434,385 | 757 cache entries | All 16 per cohort succeeded, with retries |

M3's peak amounts to about 13.5 kB per admitted session, including registry
charge, or about 2.6% of the logical budget for all 508 sessions. Its retained
state was modest at this scale. SP shared 757 compatible cache entries, with
14,687–14,695 cache hits per cohort, including retry and revisit work. Cache
hits are operations, not a percentage of users served.

Separate end-of-cohort coordination charges were 116,450–153,349 B for M3
and 65,637 B for SP. No expiry, eviction, budget refusal or bypass was observed
in the six complete cohorts. Capacity was not reached within this finite bound.
Sixteen sampled revisits per cohort all succeeded; they do not prove every
resident continuation usable indefinitely. The vector cohorts were incomplete
and cannot supply a matched full-cohort comparison.

**State limits.** Retained logical bytes, token bytes, transient allocations
and process RSS are separate quantities. Tracemalloc/RSS includes fixtures,
drivers, pools and observers, so it does not rank methods' physical memory.
M3's identical headline-depth charges make its median/p95 arithmetic projections
coincide there, but not everywhere: page 30 is 37,008 versus 37,010 B. Budget
division remains an assumption, not measured saturation. Zero session charge
never means zero server RAM or unlimited capacity.

## 6. Losing state: a small token can have a dependency behind it

The ownership controls kept keys, context and fixed data intact while changing
which Engine object and Store received a request. All 72 declared cases
completed.

| Change | M3 | SP | M5-b50 |
| --- | --- | --- | --- |
| Replace the Engine, keep its Store | Continued correctly | Continued correctly | Continued correctly |
| Replace both Engine and Store | Explicit STATE_LOST | Continued through the existing cache-miss rebuild path | Continued correctly |
| Alternate Engines sharing one Store | Continued correctly | Continued correctly | Continued correctly |
| Alternate Engines with independent Stores | Explicit STATE_LOST at page 2 | Continued through the existing cache-miss rebuild path | Continued correctly |

M3's explicit STATE_LOST response is the correct outcome for its contract.
It does not pretend a missing session is a new scroll. SP has a different
dependency: its lists are rebuildable on a cache miss under fixed data. The
vector carries its continuation with the client. That is a useful distinction
even when the server-held state is only a few kilobytes.

There were twelve expected M3 state-loss cases, each checked with its retry,
giving 24 outcomes. With independent Stores, loss occurred at page 2 during
the prefix; that case stopped rather than claiming to reach a later checkpoint.

**Ownership limits.** These were Engine-level state/routing models, not actual
crashes, network partitions, durable-store tests or service failover. M1/M2
were not in this slice. Their client-held state alone does not count as an
executed ownership test.

## 7. What each approach bought, and what it cost

| Approach | What the observations support | The price or boundary |
| --- | --- | --- |
| Vector | Existing pager reused unchanged. Batch 50 had the lowest PostgreSQL medians at the reported 60/40 depths. No retained session vector; all declared ownership cases continued correctly. | Largest explicit-ID tokens here. SR1 batch 50 uses 46+46 selection/member statements; batch 4 uses 225+225, against Window/Head check's 10+10. Batch 4 is slowest on MySQL at the shown SR1 depths. In Q1, M1 is lower at PostgreSQL early depths 3/5/10 and all MySQL early depths; M1/M2/M3 are below batch 50 at PostgreSQL page 10. |
| Query-based bounded winners | SR1 Window/Head check use 10+10 statements and peak at 768 B of compact state. The memory study's M1/M2 avoid retained server sessions. Q1 M1 has the lowest medians at PostgreSQL early depths 3/5/10 and all MySQL early depths. | Stage-specific queries/controllers; maintenance cost unmeasured. SR1 Window's cumulative cost grows sharply by page 10. The memory study's large-quota page-1 signed tokens have a 26,396 B median. No M1/M2 ownership-slice result. |
| Session-prepared lists | Short handles, about 0.5 kB signed in the memory implementation. About 6.85 MB logical peak for 508 sessions. Q1 M3 is below batch-50 vector by PostgreSQL page 10 and MySQL page 5. | Preparation is paid at stage entry: SR1 PostgreSQL direct starts at 1,354 ms cumulative median. Handles depend on authoritative state; unavailable state correctly yields STATE_LOST. |
| Shared prepared-list cache | Small signed tokens; 4,434,385 B logical peak with 757 cache entries. Cache-miss rebuild survived the ownership controls. | Needs compatible keys, reuse and build coordination. No same-result timing table here establishes its speed or saturation limit. |

Keep the memory cost beside those benefits: in the completed isolated checks
at 600/400, page-10 signed vector tokens had a median size of **438,589 B**
and p95 of **463,735 B**, with zero retained session-vector Store charge.
The isolated and ownership checks completed; the vector cohort stopped before
completion. There is no matched full-cohort comparison against the completed
session-prepared/shared-cache cohorts.

The vector offers one reusable place to manage stage progress and overlap.
That does not require every source query to be simple, nor does it mean every
alternative must carry a huge session store. The strongest comparison gives
each method its natural tools, then shows where that particular design pays.

## 8. Could these ideas be combined?

There is a reasonable next question, but not a measured answer: could a
composition use the vector's progression rules while an expensive stage
obtains candidates from a bounded prepared source or a safely shared list?
Could the continuation live client-side while small, then use an explicitly
defined server-held protocol if it grows?

Those choices address different costs. Preparing candidates changes selection
work. Sharing depends on the query and visibility key. Placement changes where
continuation state lives. A smaller encoding changes bytes. None automatically
fixes the others, and combining their best individual measurements would not
predict the combined result.

This is an untested direction within these benchmarks, not a new implementation
or a promise of the best of every method. It would need its own same-result,
retry, loss and cost checks before any claim. Nothing in this draft authorizes
that work.

## 9. The limits that travel with the story

These results are more useful as a set of design observations than as a final
score. Across the studies, data was fixed, IDs were integers, coverage was
explicit, and the environment was local VMware. The first study's aligned
sort key and record ID are index-friendly; its small quotas and adjacent
groups do not represent every distribution. The same-result study uses one
shape and one short traversal. The memory schedule is synthetic rather than
production behavior, and its final cohort portion is unfinished.

No chapter establishes general query speed, a best possible implementation,
live-view correctness, total physical-memory savings, or a concurrent-user
limit. Flat copies need preparation and maintenance; the engine study did
not measure those costs under writes. Native work counters stay engine-specific.
Saved-results materialization, compact coverage alternatives and cold-cache
performance are not established by these comparisons.

The loss cases matter. They tell us when bounded preparation is worth keeping,
when a small fetch limit still hides expensive SQL, when a client-held token
becomes costly, and when losing authoritative state must end a traversal.
They are part of evaluating the vector, not exceptions to remove from it.

## 10. Evidence and reproduction

The appendices retain the detail behind this reading path:

- [Appendix A: full timing tables](#appendix-a-full-timing-tables) contains
  the same-result and larger-quota timing matrices with their ranges and flags.
- [Appendix B: original engine-study detail](#appendix-b-original-engine-study-detail)
  contains raw-list reference tables, layout comparisons, shallow/deep plan
  amendments, search limitations and links to all 39 rebuilt example tokens.

The detailed larger-quota and memory reports, harnesses and raw measurement
evidence are not published. Their reviewed findings are summarized here;
the memory cohort remains incomplete. The same-result contract, tables,
diagnostic findings and limitations are included in this document.

The engine report's token check regenerated data and rebuilt 1,500 tokens
without database queries; their hashes matched saved measurements. That is
not a fresh oracle proof. The public reference tests check their bundled
correctness fixtures, not a reproduction of these measurements. The harnesses
and raw measurement evidence are not publicly released, so a reader cannot
reproduce the benchmark tables from the public repository alone.

The evidence is retained with sealed inventories and study-specific reviews.
Combining the reports does not change those inventories or upgrade a stopped
run to a pass. A future evidence release would need separate review and a
stated verification scope. Adopters should validate their own result contracts,
query plans, data distributions and transport limits.

## Appendix A: full timing tables

These full tables retain the original precision, ranges, selected blocks
and instability markers. The
compact views above use their medians; only Q1's compact view adds rounding.
All timings are local-VM observations on fixed synthetic data. Each study has
its own result contract, controllers and instrumentation. Do not rank engines
across separate sessions or infer a causal quota penalty across studies.

### A1. Engine study: 10M joined plan example

Each entry is one page's median [minimum–maximum] milliseconds from five
repetitions (N=5). B2 is the selected replacement block, `*` marks an unstable
page and `!` an unstable block. All selected blocks in this study were unstable
under the declared 10% range-to-median rule. Raw keyset/OFFSET results belong
to a different result contract and are not same-result competitors.

"No supported winner" does not mean similar times. The recorded plans support
the priority sort removal, but these unstable, separate-session timings do
not identify a winner or how much elapsed-time change that removal caused.
Pages 3–10 have unchanged SQL. See the
[plan discussion](#the-first-lesson-was-in-the-execution-plan).

| Records | Page | Default (ms) | Priority corrected (ms) | Outcome |
| --- | --- | --- | --- | --- |
| 10000000 | 1 | 36685.164 [36560.853–36824.675] B2! | 13.742 [13.105–15.346] B2*! | no supported winner |
| 10000000 | 2 | 18466.176 [18415.671–18609.375] B2! | 13.950 [12.358–14.159] B2*! | no supported winner |
| 10000000 | 3 | 11.600 [11.005–12.574] B2*! | 13.663 [12.860–14.608] B2*! | no supported winner |
| 10000000 | 10 | 7.956 [7.689–9.063] B2*! | 8.715 [8.029–11.354] B2*! | no supported winner |

### A2. Same-result study: 60/40

These are cumulative page-selection milliseconds through pages 1, 3 and 10,
not individual-page times. Entries are median [minimum, maximum] over five
fresh scrolls (N=5); `U` means spread above 10%. They include SQL, member lookup,
controller work, encoding and per-statement logging. Logging's contribution
was not measured. A replacement was triggered if any individual page or
declared cumulative checkpoint (pages 1/3/5/10) exceeded the 10% spread rule.
At most one replacement was allowed; nineteen of twenty cells triggered it,
and the replacement was used even when slower. Seven of 80 cumulative
checkpoints and 104 of 200 individual pages remained unstable. Page-5 and
depth-weighted statistics exist but are omitted from this view. Guest clock
warnings were unresolved.

These are the SR1 per-page Window/Head check implementations, not Q1's later
bounded preparation controllers. SR1 Window and Head check carry keyset cursors
plus a bounded list of earlier winners. Prepared list builds each priority
stage on first use and returns a handle and revision; the vector carries
explicit record-ID coverage. The client and database ran on separate VMs on
the same local virtual network, with no WAN latency injected. Page size is
50 groups; vector batch size is
candidate-fetch size. Both eligibility forms and every configuration remain
below. See the [compact view and observations](#same-result-timings-cumulative-cost-from-the-first-request).

**PostgreSQL, 60/40 quotas**

| Form | Method | Page 1 | Page 3 | Page 10 |
| --- | --- | ---: | ---: | ---: |
| direct | Window | 194 [191, 204] | 992 [967, 994] | 4,257 [4,213, 4,282] |
| direct | Head check | 1,373 [1,365, 1,426] | 1,386 [1,380, 1,440] | 1,438 [1,434, 1,496] |
| direct | Prepared list | 1,354 [1,326, 1,384] | 1,370 [1,342, 1,402] | 1,502 [1,464, 1,545] |
| direct | Vector, batch 4 | 55 [53, 59] U | 252 [249, 275] U | 875 [851, 928] |
| direct | Vector, batch 50 | 22 [21, 23] | 160 [154, 167] | 637 [606, 649] |
| normalized | Window | 198 [196, 208] | 948 [941, 986] | 4,062 [4,041, 4,181] |
| normalized | Head check | 3,324 [3,289, 3,364] | 3,338 [3,303, 3,379] | 3,391 [3,358, 3,430] |
| normalized | Prepared list | 3,345 [3,329, 3,407] | 3,362 [3,346, 3,427] | 3,507 [3,494, 3,565] |
| normalized | Vector, batch 4 | 59 [57, 61] | 258 [247, 281] U | 860 [836, 950] U |
| normalized | Vector, batch 50 | 26 [26, 28] | 176 [170, 178] | 662 [645, 674] |

**MySQL, 60/40 quotas**

| Form | Method | Page 1 | Page 3 | Page 10 |
| --- | --- | ---: | ---: | ---: |
| direct | Window | 404 [385, 411] | 4,989 [4,699, 5,013] | 21,162 [20,401, 21,649] |
| direct | Head check | 4,126 [3,880, 4,176] | 10,553 [9,955, 10,712] | 10,686 [10,070, 10,838] |
| direct | Prepared list | 3,899 [3,843, 4,127] | 10,050 [10,016, 10,550] | 10,223 [10,176, 10,721] |
| direct | Vector, batch 4 | 5,327 [5,073, 5,953] U | 20,484 [19,476, 21,255] | 23,576 [22,514, 24,435] |
| direct | Vector, batch 50 | 629 [618, 639] | 4,149 [4,096, 4,329] | 5,166 [5,133, 5,410] |
| normalized | Window | 525 [499, 602] U | 5,035 [4,864, 5,177] | 21,002 [20,184, 21,450] |
| normalized | Head check | 6,260 [5,880, 6,372] | 12,681 [12,080, 12,916] | 12,815 [12,206, 13,047] |
| normalized | Prepared list | 6,244 [5,887, 6,317] | 12,847 [12,424, 12,941] | 13,035 [12,603, 13,119] |
| normalized | Vector, batch 4 | 7,403 [7,007, 7,506] | 23,369 [22,033, 23,418] | 26,598 [25,036, 26,708] |
| normalized | Vector, batch 50 | 918 [871, 940] | 4,703 [4,460, 4,770] | 5,744 [5,486, 5,826] |

### A3. Larger-quota study: Q1, 600/400

Entries are cumulative milliseconds, median [minimum, maximum] over five fresh
chains (N=5); `U` marks spread above 10% from unrounded measurements. All ten
cells selected their one replacement block, even if slower. Direct eligibility,
1M records, page size 50 groups and the 30-page prefix are fixed within this
study. M1/M2 prepare bounded priority winners on stage entry; M3 retains
prepared selections and replay state server-side. M5-b4/b50 are vector fetch
batches, not page sizes. Per-statement instrumentation is included.

The early table preserves all configurations on both engines. It is the
unrounded source of the [compact Q1 view](#the-counterexample-when-prepared-work-pays-off).
The studies use different quota/controller work in separate sessions, so
their differences do not isolate a causal quota penalty. The result is a
1,500-result prefix, not exhaustion.

| Engine | Method | Through page 1 (ms) | Through page 3 (ms) | Through page 5 (ms) | Through page 10 (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| PostgreSQL | M1 | 182.489 [181.244, 184.265] | 195.324 [193.263, 211.061] | 205.830 [203.576, 221.222] | 233.329 [229.621, 249.696] |
| PostgreSQL | M2 | 1363.251 [1340.370, 1377.778] | 1375.140 [1369.130, 1390.051] | 1384.866 [1379.735, 1400.437] | 1409.582 [1404.578, 1424.858] |
| PostgreSQL | M3 | 1350.871 [1339.564, 1377.476] | 1365.882 [1352.167, 1391.148] | 1401.505 [1365.062, 1551.879] U | 1434.578 [1401.254, 1587.552] U |
| PostgreSQL | M5-b4 | 51.142 [50.878, 57.084] U | 329.156 [317.653, 345.988] | 786.971 [770.470, 813.378] | 2643.454 [2603.837, 2906.529] U |
| PostgreSQL | M5-b50 | 22.782 [21.848, 24.479] U | 202.533 [195.821, 207.895] | 538.167 [512.728, 663.809] U | 1969.026 [1896.157, 2105.241] U |
| MySQL | M1 | 400.299 [380.066, 431.244] U | 416.270 [394.741, 446.511] U | 429.121 [408.120, 460.395] U | 460.904 [442.049, 492.533] U |
| MySQL | M2 | 3949.033 [3928.389, 3952.608] | 3964.510 [3943.378, 3966.941] | 3977.334 [3955.756, 3980.181] | 4011.499 [3988.632, 4013.328] |
| MySQL | M3 | 3876.653 [3862.292, 3927.596] | 3916.925 [3878.560, 4061.088] | 3931.972 [3893.708, 4075.599] | 3975.027 [3934.749, 4114.208] |
| MySQL | M5-b4 | 5250.932 [5130.201, 5344.723] | 17059.003 [16863.020, 17257.381] | 28653.582 [28213.860, 28983.894] | 55891.245 [55615.848, 56982.741] |
| MySQL | M5-b50 | 615.962 [602.232, 637.426] | 2561.857 [2528.728, 2612.173] | 4652.214 [4586.960, 4742.853] | 9920.482 [9772.287, 9959.040] |

#### Q1 headroom: pages 20 and 30

These separate headroom checkpoints include the end of the second priority
stage and the sweeper. They are cumulative times, not typical user depths.
The wide MySQL M1 page-30 range contains a retained single-statement outlier
of unknown cause; it does not establish usual behavior for the method.

| Engine | Method | Through page 20 (ms) | Through page 30 (ms) |
| --- | --- | ---: | ---: |
| PostgreSQL | M1 | 586.752 [559.981, 603.308] | 4987.824 [4980.426, 4998.435] |
| PostgreSQL | M2 | 1490.766 [1475.092, 1492.460] | 1567.849 [1559.424, 1577.121] |
| PostgreSQL | M3 | 1538.052 [1494.941, 1681.354] U | 1882.207 [1790.657, 2187.427] U |
| PostgreSQL | M5-b4 | 10284.627 [10111.777, 10364.239] | 16058.867 [15820.011, 16172.773] |
| PostgreSQL | M5-b50 | 8272.778 [8222.571, 8459.598] | 12779.500 [12602.722, 13020.892] |
| MySQL | M1 | 1765.463 [1754.776, 1781.817] | 25456.192 [25029.819, 52070.971] U |
| MySQL | M2 | 9471.993 [9323.898, 9488.100] | 10709.506 [10552.373, 10715.561] |
| MySQL | M3 | 9293.720 [9212.700, 9443.563] | 10379.155 [10290.932, 10512.683] |
| MySQL | M5-b4 | 202520.722 [201486.905, 204219.046] | 208529.970 [207434.460, 210132.553] |
| MySQL | M5-b50 | 36920.304 [36712.276, 37209.932] | 41282.783 [41243.972, 41655.536] |

## Appendix B: original engine-study detail

You can stop before this appendix if the main story answered your question.
This is the original engine study retained for detail and traceability,
including its full tables and token examples. Its findings overlap the
earlier summaries; they are not additional results. All claims in this
appendix refer to that study's scope, not the later same-result or memory
studies. Numbers, tables and limitations are unchanged; heading levels and
the same-result cross-reference have been adapted for this document.

### State-vector pagination: fixed-data benchmark observations

> Fixed-data observations from one local VMware environment. These are completed measurements, not a claim of general query speed.

#### What we found

State-vector pagination combines overlapping stages into one scroll. To avoid repeats, it remembers earlier results that a later stage could return again. These are called exclusions. This report tests it on three synthetic feeds: plain, reservations and grouped.

1. **Correct results:** all 34 tested combinations of engine, feed, size and layout matched the reference results. At 100k and 1M records, this covers the whole feed. At 10M, it covers the first 500 pages.
2. **It forgets what it no longer needs:** an exclusion can be removed once no remaining scan can reach it. In the 10M examples, exclusions fall from 100 to 0 by page 10 in the plain and reservations feeds. In the grouped feed, they fall from 200 to 82 by page 5, then stay at 82 through page 10. On each of those pages, 80 are record IDs from 40 groups that earlier stages selected and the final scan has not reached, and 2 are from the group that scan is currently passing.
3. **Measured size:** the largest token on the measured pages was 6,297 bytes. These runs store state as record IDs and have a limited number of earlier results to remember, so this is not a general size limit.
4. **Queries still matter:** the saved MySQL plans show two query problems and their fixes. Neither fix changed the results. The pattern needs well-designed queries; it does not make queries fast.
5. **What this does not show:** these runs do not show that the pattern is faster or better than another method that returns the same results. The timings are supporting observations, not a speed claim. The runs also do not measure how many repeats or missed results the pattern prevents compared with other methods. In the checked results from the large datasets, holding back reserved records does not change the results; only the smaller correctness tests cover cases where it does.

#### What was tested

State-vector pagination combines ordered stages into one scroll. Its continuation records where each stage stopped and which results later stages must exclude. A cursor is the ordered position from which a scan resumes. Reservations hold some records for a later stage instead of allowing an earlier stage to select them.

Overlap is why the continuation carries exclusions as well as cursors. The same record can match several stages. Without remembering earlier selections that a later scan can still reach, that scan could return them again. Exclusions prevent those repeats and can be removed once no remaining scan can reach them.

On the tested fixed synthetic data, the composition produced the declared ordered results. The saved plans show why join order and a seekable cursor matter. These measurements do not establish a timing winner, rank engines, or provide a general bound on pagination cost.

A cell is one engine, profile, dataset size and layout. A block is five repeated traversals for a cell and method. An unstable result exceeds the protocol’s 10% range-to-median threshold; an unstable block contains at least one such result. Unstable means noisy, not incorrect.

Shallow means pages 1–10, the protocol’s realistic-depth sample rather than measured scroll analytics. Deep means pages 50, 100 and 500, a separate headroom sample. The datasets contain 100k, 1M and 10M base records with integer IDs.

The profiles are plain staged, reservations and grouped. Priority and secondary/owner stages have quotas of 60 and 40 selections, followed by an unlimited final scan. Pages contain at most 50 selections. Reservations begin with 200 claimed IDs. Grouped fixtures have two adjacent members per group and 200 partially reserved groups, with one claimed member each. These counts stay fixed as the dataset grows. All three feeds store exclusions and pending reservations as explicit record IDs, including in the grouped feed, and the client carries the complete state. The specification also describes [other ways to represent covered records](./kc-state-vector.md#exclusions-describe-sets-of-items), including group spans, tag or category predicates and covered-prefix predicates. These runs do not test those options, so the token sizes apply only to state stored as explicit record IDs.

- **Plain:** three overlapping stages with one record per result. About 40% of records match the first stage and about 35% match the second. The final scan covers every record. A record can match several stages but is returned only once.
- **Reservations:** the first stage uses the same 40% rule as plain. The second stage can use 200 reserved records plus about 8% of the others. Other stages skip the reserved records until the second stage finishes. Any it did not use can then appear in the final scan.
- **Grouped:** each group has two records. A result normally covers both, so neither is returned again. The first stage checks the record, its group and its category. In 200 groups, one record is reserved for the second stage, which uses only those records to choose its results. Until that stage finishes, a result from another stage leaves out the reserved record but can still use the other one. Any unused reservations can then appear in the final scan.

Overlap is common in this test data. At 10M records, 1,401,288 plain records match both of the first two stages, and in all three feeds the final scan includes every record. However, the first two stages can select only 100 results in total, covering up to 200 records in the grouped feed. This limits how many earlier selections these runs need to remember. These runs do not test large quotas, many overlapping stages or large numbers of earlier selections that stay within reach for many pages.

These large datasets barely test how reservations affect results. Across the checked results (the full 100k and 1M feeds, and the first 500 pages at 10M), the reservations and grouped feeds return exactly the same results even if reserved records are not held back for the second stage. In the reservations feed, 1 of the 40 second-stage results uses a reserved record at 100k, and none do at 1M or 10M. In the grouped feed, all 40 use reserved records, but no group is split between results. Pending reservations still add to the token size. All of these datasets release unused reserved records, so they do not test the rule that omits them instead. The smaller correctness tests cover both cases. Holding records back changes the results in 12 of those 33 tests, and 7 of the 12 split a group between results. Omitting unused reserved records instead of releasing them changes the results in 6 tests, including 3 that holding back does not change. All four engines passed all 33 tests. These tests do not measure timings or token sizes.

Joined SQL evaluates record, group and category predicates through many-to-one joins. Flat SQL copies the values into one table with covering indexes. Search uses a denormalized index. Page costs include member lookups but exclude presentation hydration.

Recorded versions: PostgreSQL 19.0, MySQL 8.4.13, OpenSearch 3.10.0, Elasticsearch 9.5.6. The database VM has 4 vCPUs and 16384 MiB RAM; the separate client has 2 vCPUs and 4096 MiB RAM. Only one engine runs at a time. Equal VM resources do not imply equal internal caches.

#### Correctness and its scope

The accepted correctness gate covers 34 cells: 23 full traversals at 100k/1M, including exhaustion, and 11 prefix-only checks through request 500 at 10M. It includes one Elasticsearch compatibility cell: grouped 100k, flat/index layout. Elasticsearch has shallow measurements only and is not a fourth full performance study.

The original reference calculation walks the dataset stage by stage, keeping the selected set and applying quotas, reservations and grouping without pager cursors, tokens or retirement. Later audits reuse that calculation or its saved expected rows; they are not newly independent oracle implementations.

The offline evidence audit for this report rehashes stored expected prefixes, matches measured records to accepted page logs and recounts those logs. That audit does not rerun the full dataset generator, full oracle, adapter controls, database reads or live environment checks. The token check described under "What a token looks like" was separate: it regenerated the three 10M datasets in memory and rebuilt the tokens, but did not rerun the oracle or any database queries. Pinned hashes preserve the accepted evidence for the steps that the audit does not rerun. Fixed-data correctness does not establish a live-view contract.

#### Logical state and setup

The largest output token among measured pages is **6,297 B**, with 200 retained exclusion IDs (grouped, 10,000,000 records, page 2). This covers measured pages 1–10 and 50/100/500 in the original and amendment runs, both blocks, and their included engines/layouts. It is not a maximum over intervening pages or arbitrary workloads. Tokens are unsigned JSON; signing, encoding and transport envelopes add bytes.

Each pattern continuation token contains a format version, a plan fingerprint, the current stage, each stage's cursor, selection count and completion status, retained exclusions, pending reservations, and an omission list that stays empty in these runs. Each exclusion contains a record ID and the position used to decide when it can be removed.

For the general ideas, see the specification's [example vector](./kc-state-vector.md#the-vector-as-an-object), [four-stage example](./kc-state-vector.md#how-it-evolves--four-stages-over-five-pages) and [reservations section](./kc-state-vector.md#reservations-for-a-later-stage). These examples use a different token layout from the benchmark and do not show its measured sizes.

##### What a token looks like

These examples come from tokens rebuilt after the measurements, using the same pager code and regenerated 10M synthetic data, without a database. They are not copies of token bodies saved during the runs. For pages 1–500 of each feed, all 1,500 rebuilt tokens match the SHA-256 hashes saved in the replacement block of the original deep MySQL flat runs. This checks that the tokens are the same; it does not independently prove that the results are correct. The saved hashes and benchmark code are not public, so readers cannot check these matches themselves. Byte sizes are for the complete unsigned tokens.

###### Plain, page 10: complete token, 315 bytes

This example is formatted for readability. The [exact 315-byte token](./benchmark-tokens/plain-page-10.json) has no extra spaces or line breaks.

```json
{
  "coverage": [],
  "omitted": [],
  "pending": [],
  "plan": "97c8f3faf0afda126ef29c46798e370ac9e5dcf92e39c372c695b57b511a8e82",
  "stage": 2,
  "stages": [
    { "cursor": [9999856, "9999856"], "done": true, "selected": 60 },
    { "cursor": [9999824, "9999824"], "done": true, "selected": 40 },
    { "cursor": [9999501, "9999501"], "done": false, "selected": 400 }
  ],
  "v": 1
}
```

Stage numbers start at 0. The first two stages have reached their quotas of 60 and 40, and the final scan has selected 400. After 500 results, this token has no exclusions left to carry.

The next two examples are shortened for readability and are not valid tokens. Cursors and exclusions show only record IDs, and … marks values left out. Other token fields are also left out. The complete versions are linked in the pages 1–10 tables below.

###### Reservations, page 1: shortened, 3,754 bytes in full

```text
stage: 0
stages:
  first:  cursor 9999876, selected 50
  second: not started
  final:  not started
coverage: 50 exclusions [9999876, 9999879, …, 10000000]
pending: 200 reservations [51846, 60257, …, 9889851]
```

All 200 reservations are still waiting for the second stage.

###### Grouped, page 10: shortened, 2,774 bytes in full

```text
stage: 2
stages:
  first:  cursor 9999678, selected 60, done
  second: cursor 8347682, selected 40, done
  final:  cursor 9999082, selected 400
coverage: 82 exclusions
  [8347681 and 8347682 (one group), …, 9999081 and 9999082 (one group)]
pending: none
```

The final scan is partway through the group containing 9999081 and 9999082. Both IDs stay in the token until the scan has passed the whole group. Other exclusions remain for groups selected by earlier stages that the final scan has not reached yet.

###### All tokens for pages 1–10

These tables cover all three 10M feeds, including the three examples above. Each JSON link opens the complete unsigned token, with no extra formatting or final newline, so readers can check its size and counts. The tokens were rebuilt as described above. Their sizes and counts also match the original MySQL flat runs for pages 1–10. The SHA-256 matches are with the original deep runs, which passed through the same pages.

**Plain**

| Page | Full token | Size (bytes) | Exclusions | Pending reservations |
| ---: | --- | ---: | ---: | ---: |
| 1 | [JSON](./benchmark-tokens/plain-page-01.json) | 1,783 | 50 | 0 |
| 2 | [JSON](./benchmark-tokens/plain-page-02.json) | 3,297 | 100 | 0 |
| 3 | [JSON](./benchmark-tokens/plain-page-03.json) | 1,303 | 33 | 0 |
| 4 | [JSON](./benchmark-tokens/plain-page-04.json) | 315 | 0 | 0 |
| 5 | [JSON](./benchmark-tokens/plain-page-05.json) | 315 | 0 | 0 |
| 6 | [JSON](./benchmark-tokens/plain-page-06.json) | 315 | 0 | 0 |
| 7 | [JSON](./benchmark-tokens/plain-page-07.json) | 315 | 0 | 0 |
| 8 | [JSON](./benchmark-tokens/plain-page-08.json) | 315 | 0 | 0 |
| 9 | [JSON](./benchmark-tokens/plain-page-09.json) | 315 | 0 | 0 |
| 10 | [JSON](./benchmark-tokens/plain-page-10.json) | 315 | 0 | 0 |

**Reservations**

| Page | Full token | Size (bytes) | Exclusions | Pending reservations |
| ---: | --- | ---: | ---: | ---: |
| 1 | [JSON](./benchmark-tokens/reservations-page-01.json) | 3,754 | 50 | 200 |
| 2 | [JSON](./benchmark-tokens/reservations-page-02.json) | 3,300 | 100 | 0 |
| 3 | [JSON](./benchmark-tokens/reservations-page-03.json) | 2,203 | 63 | 0 |
| 4 | [JSON](./benchmark-tokens/reservations-page-04.json) | 1,214 | 30 | 0 |
| 5 | [JSON](./benchmark-tokens/reservations-page-05.json) | 1,124 | 27 | 0 |
| 6 | [JSON](./benchmark-tokens/reservations-page-06.json) | 854 | 18 | 0 |
| 7 | [JSON](./benchmark-tokens/reservations-page-07.json) | 644 | 11 | 0 |
| 8 | [JSON](./benchmark-tokens/reservations-page-08.json) | 524 | 7 | 0 |
| 9 | [JSON](./benchmark-tokens/reservations-page-09.json) | 344 | 1 | 0 |
| 10 | [JSON](./benchmark-tokens/reservations-page-10.json) | 315 | 0 | 0 |

**Grouped**

| Page | Full token | Size (bytes) | Exclusions | Pending reservations |
| ---: | --- | ---: | ---: | ---: |
| 1 | [JSON](./benchmark-tokens/grouped-page-01.json) | 5,252 | 100 | 200 |
| 2 | [JSON](./benchmark-tokens/grouped-page-02.json) | 6,297 | 200 | 0 |
| 3 | [JSON](./benchmark-tokens/grouped-page-03.json) | 4,873 | 152 | 0 |
| 4 | [JSON](./benchmark-tokens/grouped-page-04.json) | 2,894 | 86 | 0 |
| 5 | [JSON](./benchmark-tokens/grouped-page-05.json) | 2,774 | 82 | 0 |
| 6 | [JSON](./benchmark-tokens/grouped-page-06.json) | 2,774 | 82 | 0 |
| 7 | [JSON](./benchmark-tokens/grouped-page-07.json) | 2,774 | 82 | 0 |
| 8 | [JSON](./benchmark-tokens/grouped-page-08.json) | 2,774 | 82 | 0 |
| 9 | [JSON](./benchmark-tokens/grouped-page-09.json) | 2,774 | 82 | 0 |
| 10 | [JSON](./benchmark-tokens/grouped-page-10.json) | 2,774 | 82 | 0 |

In these runs, plain has no exclusions left from page 4, and reservations has none left by page 10. Grouped stays at 82 from page 5 to page 10. On each of those pages, 80 are record IDs from 40 groups that earlier stages selected and the final scan has not reached, and 2 are from the group that scan is currently passing. These results are for this synthetic data; they are not general size limits.

##### Measured state and setup

This table shows token state on pages 50, 100 and 500 of the original deep MySQL flat pattern runs at 10M. Each JSON link opens the complete rebuilt token, which matches the SHA-256 saved in the replacement block of these runs. The sizes and counts for pages 1–10 are in the tables above. Those results come from separate sessions, so do not treat the two sets of tables as one continuous sequence or a latency curve.

| Feed | Page | Full token | Size (bytes) | Exclusions | Pending reservations |
| --- | ---: | --- | ---: | ---: | ---: |
| Plain | 50 | [JSON](./benchmark-tokens/plain-page-50.json) | 316 | 0 | 0 |
| Plain | 100 | [JSON](./benchmark-tokens/plain-page-100.json) | 316 | 0 | 0 |
| Plain | 500 | [JSON](./benchmark-tokens/plain-page-500.json) | 317 | 0 | 0 |
| Reservations | 50 | [JSON](./benchmark-tokens/reservations-page-50.json) | 316 | 0 | 0 |
| Reservations | 100 | [JSON](./benchmark-tokens/reservations-page-100.json) | 316 | 0 | 0 |
| Reservations | 500 | [JSON](./benchmark-tokens/reservations-page-500.json) | 317 | 0 | 0 |
| Grouped | 50 | [JSON](./benchmark-tokens/grouped-page-50.json) | 2,775 | 82 | 0 |
| Grouped | 100 | [JSON](./benchmark-tokens/grouped-page-100.json) | 2,775 | 82 | 0 |
| Grouped | 500 | [JSON](./benchmark-tokens/grouped-page-500.json) | 2,716 | 80 | 0 |

Only the final scan is active at the measured deep targets. Plain and reservation runs have zero exclusions there, so they do not test heavy overlap at depth. Grouped coverage may retain members selected ahead of that scan and the group currently being crossed; retirement waits until the whole group is unreachable. Later token size is not the peak.

The first request has no input token; its initial reservation set is reconstructed before selection. Initial claim bytes are a component, not a separately measured complete initial vector. Output bytes include pending claims and exclusions. Transient server bytes are logical serialized vector size, equal to output token bytes here, not peak process memory or database storage. Persistent session-vector bytes are zero.

Initial claim setup below is from the original shallow run, MySQL, 10M records. Claim construction is one standalone Python measurement outside page timings, not a repeated latency estimate.

| Profile / layout | Initial claims (bytes) | Achieved claims | Claim construction (ms) |
| --- | --- | --- | --- |
| grouped / flat | 1971 | 200 | 4548.647 |
| grouped / joined | 1971 | 200 | 4532.168 |
| plain / flat | 2 | 0 | 0.002 |
| reservations / flat | 1970 | 200 | 8984.239 |

Load, index-build and flat-data preparation times were not recorded. The saved dataset-construction counter times only the Python generator; it is omitted here and cannot compare preparation costs for flat and joined layouts. Dataset/claim construction and ingestion/materialization are outside ordinary page timings. First-page plan/vector setup is included where the shallow runner performs it; deep target measurements start from established continuations. Flat copies must be prepared and maintained, but neither preparation cost nor maintenance under writes was measured.

#### Query work and plans

For the first 10M grouped joined MySQL priority query, the default plan sends approximately 3,360,000 rows into a sort. The corrected ordered records-index scan emits 161 rows and has no sort. Those counts refer to different operators and are not a reduction ratio. STRAIGHT_JOIN changes only priority requests on pages 1–2. Check every stage’s plan at the largest relevant size and selectivity.

The separate cursor amendment replaces tuple comparison with an equivalent disjunction. Its 90 pre-timing ordered range checks emit 50–53 rows per LIMIT 50. The original deep MySQL observations measure the original cursor form, not an inherent depth cost of this pattern. OFFSET has no cursor rewrite. Native iterator rows are not physical I/O, and counters cannot be compared across engines.

Saved measured and diagnostic requests in both blocks are matched across each amendment. Parameters and every other part of each request are checked for equality except the approved cursor rewrite and scoped STRAIGHT_JOIN. The cursor check also covers requests used to advance to deep targets, including the early priority stage.

The following selector-level counters come from the original shallow 10M flat MySQL pattern run. Consumed/fetched candidates and query counts are above-engine instrumentation, not entries examined by the engine. A small returned batch does not prove an early-stopping access plan.

| Profile | Page | Consumed candidates | Fetched candidates | Queries |
| --- | --- | --- | --- | --- |
| plain | 1 | 50 | 50 | 1 |
| plain | 2 | 50 | 100 | 2 |
| plain | 10 | 50 | 50 | 1 |
| reservations | 1 | 50 | 50 | 1 |
| reservations | 2 | 50 | 100 | 2 |
| reservations | 10 | 50 | 50 | 1 |
| grouped | 1 | 74 | 100 | 4 |
| grouped | 2 | 54 | 100 | 4 |
| grouped | 10 | 99 | 100 | 4 |

#### Timing evidence: supporting observations only

> Every timing entry is median [min–max] milliseconds, N=5. If any target in a block has (max−min)/median >10%, the entire block is replaced once. The replacement is selected even when still unstable; the original is retained as superseded. Nothing is pooled. At sub-millisecond durations, small absolute jitter can trigger this strict rule.

**Markers in every timing table:** B1/B2 identifies the block; * marks an unstable page; ! marks an unstable block; ~ marks a superseded block. Without ~, the displayed block is selected. A page without * is within the threshold for that block, not proof of general stability.

| Run | Unstable selected blocks / blocks | Unstable selected depths / depths | Superseded blocks |
| --- | --- | --- | --- |
| Original shallow | 102 / 102 | 956 / 1020 | 102 |
| Priority corrected | 3 / 3 | 30 / 30 | 3 |
| Original deep | 99 / 99 | 277 / 288 | 99 |
| Cursor corrected | 36 / 36 | 104 / 108 | 36 |

Every selected block is unstable. Given this variability and the separate sessions, the representation comparisons support no timing winner. No engine ranking, speed ratio or median difference is reported. Full original/replacement summaries are not published; the tables below are selected views.

##### Shallow: pattern, 10M flat

This table shows only the pattern. Keyset and OFFSET return raw records without stages, reservations or grouping, so their results are in [a separate section](#raw-list-paging-separate-reference-measurements), including where their times are lower. Each engine ran separately.

"No supported winner" does not mean the times are similar. It means these unstable, separate-session measurements cannot establish a winner or how much of a timing difference a change caused. For STRAIGHT_JOIN, the supported finding is the query-plan change.

| Engine | Profile | Method | Page 1 (ms) | Page 2 (ms) | Page 10 (ms) |
| --- | --- | --- | --- | --- | --- |
| PostgreSQL | plain | pattern | 1.375 [1.141–1.773] B2*! | 3.236 [3.028–3.575] B2*! | 0.746 [0.675–0.890] B2*! |
| PostgreSQL | reservations | pattern | 2.228 [2.067–3.039] B2*! | 3.688 [3.594–4.810] B2*! | 0.823 [0.815–0.982] B2*! |
| PostgreSQL | grouped | pattern | 5.938 [5.076–6.080] B2*! | 7.260 [7.050–8.860] B2*! | 5.677 [5.188–6.491] B2*! |
| MySQL | plain | pattern | 1.799 [1.499–2.370] B2*! | 5.042 [4.655–5.257] B2*! | 0.939 [0.912–1.134] B2*! |
| MySQL | reservations | pattern | 4.273 [3.900–4.765] B2*! | 6.689 [6.658–7.218] B2! | 1.081 [0.926–1.327] B2*! |
| MySQL | grouped | pattern | 11.508 [10.602–11.848] B2*! | 11.576 [10.775–12.136] B2*! | 8.355 [7.471–9.036] B2*! |
| OpenSearch | plain | pattern | 8.893 [8.183–13.276] B2*! | 21.669 [17.786–84.042] B2*! | 8.145 [6.920–9.304] B2*! |
| OpenSearch | reservations | pattern | 15.963 [11.300–66.265] B2*! | 30.548 [21.061–70.278] B2*! | 9.789 [7.667–11.362] B2*! |
| OpenSearch | grouped | pattern | 43.261 [28.576–124.859] B2*! | 45.496 [29.638–62.791] B2*! | 33.941 [28.650–42.825] B2*! |

##### Shallow: grouped representations, all sizes

These pattern runs have the same declared grouped result. Each row is one page/size comparison from separate sessions; every contributing block is unstable. The outcome applies to all representations shown in that row. MySQL joined uses the default plan here; the corrected runs are shown separately.

| Records | Page | PostgreSQL joined (ms) | PostgreSQL flat (ms) | MySQL joined (ms) | MySQL flat (ms) | OpenSearch index (ms) | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 100000 | 1 | 6.875 [6.577–7.670] B2*! | 5.687 [5.306–6.529] B2*! | 205.918 [199.518–211.932] B2! | 9.769 [9.389–10.374] B2*! | 36.024 [25.177–46.247] B2*! | no supported winner |
| 100000 | 2 | 8.616 [8.134–9.282] B2*! | 7.099 [6.814–7.676] B2*! | 110.287 [109.358–113.945] B2! | 10.228 [9.909–11.140] B2*! | 39.645 [27.835–41.714] B2*! | no supported winner |
| 100000 | 10 | 5.805 [4.770–6.796] B2*! | 5.458 [5.122–5.786] B2*! | 7.420 [6.576–8.333] B2*! | 7.212 [6.889–8.084] B2*! | 26.882 [22.646–33.005] B2*! | no supported winner |
| 1000000 | 1 | 6.497 [6.084–6.686] B2! | 6.168 [5.712–6.668] B2*! | 2409.753 [2401.411–2444.730] B2! | 10.469 [9.644–11.396] B2*! | 37.991 [24.492–65.982] B2*! | no supported winner |
| 1000000 | 2 | 8.639 [8.081–8.919] B2! | 7.224 [6.758–7.456] B2! | 1217.084 [1203.400–1232.179] B2! | 10.556 [9.950–11.901] B2*! | 40.522 [27.451–44.227] B2*! | no supported winner |
| 1000000 | 10 | 6.184 [5.564–6.625] B2*! | 5.893 [5.620–7.003] B2*! | 8.154 [7.754–8.371] B2! | 8.111 [7.634–8.488] B2*! | 30.262 [23.857–38.112] B2*! | no supported winner |
| 10000000 | 1 | 6.791 [6.449–7.012] B2! | 5.938 [5.076–6.080] B2*! | 36685.164 [36560.853–36824.675] B2! | 11.508 [10.602–11.848] B2*! | 43.261 [28.576–124.859] B2*! | no supported winner |
| 10000000 | 2 | 8.551 [8.100–8.930] B2! | 7.260 [7.050–8.860] B2*! | 18466.176 [18415.671–18609.375] B2! | 11.576 [10.775–12.136] B2*! | 45.496 [29.638–62.791] B2*! | no supported winner |
| 10000000 | 10 | 5.754 [5.669–6.967] B2*! | 5.677 [5.188–6.491] B2*! | 7.956 [7.689–9.063] B2*! | 8.355 [7.471–9.036] B2*! | 33.941 [28.650–42.825] B2*! | no supported winner |

##### Shallow: MySQL grouped joined, default versus STRAIGHT_JOIN

| Records | Page | Default (ms) | Priority corrected (ms) | Outcome |
| --- | --- | --- | --- | --- |
| 100000 | 1 | 205.918 [199.518–211.932] B2! | 10.487 [10.153–13.841] B2*! | no supported winner |
| 100000 | 2 | 110.287 [109.358–113.945] B2! | 11.264 [10.213–12.348] B2*! | no supported winner |
| 100000 | 3 | 10.838 [10.411–11.487] B2! | 11.295 [10.430–11.932] B2*! | no supported winner |
| 100000 | 10 | 7.420 [6.576–8.333] B2*! | 7.246 [6.860–8.874] B2*! | no supported winner |
| 1000000 | 1 | 2409.753 [2401.411–2444.730] B2! | 11.504 [10.876–13.542] B2*! | no supported winner |
| 1000000 | 2 | 1217.084 [1203.400–1232.179] B2! | 11.668 [11.443–14.774] B2*! | no supported winner |
| 1000000 | 3 | 11.059 [10.733–11.543] B2! | 11.626 [11.108–13.416] B2*! | no supported winner |
| 1000000 | 10 | 8.154 [7.754–8.371] B2! | 7.867 [7.574–8.541] B2*! | no supported winner |
| 10000000 | 1 | 36685.164 [36560.853–36824.675] B2! | 13.742 [13.105–15.346] B2*! | no supported winner |
| 10000000 | 2 | 18466.176 [18415.671–18609.375] B2! | 13.950 [12.358–14.159] B2*! | no supported winner |
| 10000000 | 3 | 11.600 [11.005–12.574] B2*! | 13.663 [12.860–14.608] B2*! | no supported winner |
| 10000000 | 10 | 7.956 [7.689–9.063] B2*! | 8.715 [8.029–11.354] B2*! | no supported winner |

At 10M page 3, medians are 11.60 and 13.66 ms, with non-overlapping ranges despite identical SQL. Pages 3–10 use unchanged SQL. These observations show session differences, not a benefit or penalty attributable to STRAIGHT_JOIN. The supported plan finding is page-1 sort removal. This variant still uses the residual tuple cursor.

##### Shallow: Elasticsearch compatibility only, grouped 100k

Flat/index layout, pages 1/2/10. The pattern returns grouped staged selections. Keyset and OFFSET results are in [the separate raw-list section](#raw-list-paging-separate-reference-measurements). This is not a full engine comparison.

| Method | Page 1 (ms) | Page 2 (ms) | Page 10 (ms) |
| --- | --- | --- | --- |
| pattern | 33.762 [26.818–48.093] B2*! | 34.832 [29.670–52.261] B2*! | 29.037 [22.690–33.712] B2*! |

##### Deep headroom: pattern, original runs, 10M flat

This table shows only the pattern. Keyset and OFFSET results are in [the separate raw-list section](#raw-list-paging-separate-reference-measurements). Each engine ran separately.

| Engine | Profile | Method | Page 50 (ms) | Page 100 (ms) | Page 500 (ms) |
| --- | --- | --- | --- | --- | --- |
| PostgreSQL | plain | pattern | 0.865 [0.694–0.995] B2*! | 0.773 [0.709–0.842] B2*! | 0.779 [0.704–0.863] B2*! |
| PostgreSQL | reservations | pattern | 0.749 [0.710–0.873] B2*! | 0.755 [0.714–0.845] B2*! | 0.835 [0.722–0.941] B2*! |
| PostgreSQL | grouped | pattern | 5.848 [5.622–6.463] B2*! | 6.031 [5.203–7.026] B2*! | 5.851 [5.703–6.179] B2! |
| MySQL | plain | pattern | 1.465 [1.385–1.768] B2*! | 1.881 [1.521–1.985] B2*! | 4.741 [4.205–4.853] B2*! |
| MySQL | reservations | pattern | 1.373 [1.262–1.865] B2*! | 1.975 [1.583–2.202] B2*! | 4.723 [4.166–4.814] B2*! |
| MySQL | grouped | pattern | 9.703 [9.305–10.504] B2*! | 12.213 [11.729–12.557] B2! | 24.207 [23.620–24.394] B2! |
| OpenSearch | plain | pattern | 3.393 [2.572–4.098] B2*! | 3.514 [2.531–5.598] B2*! | 2.413 [2.189–4.068] B2*! |
| OpenSearch | reservations | pattern | 3.229 [2.356–4.527] B2*! | 2.704 [2.388–4.819] B2*! | 2.400 [2.177–5.467] B2*! |
| OpenSearch | grouped | pattern | 11.954 [10.244–12.370] B2*! | 12.858 [10.981–17.921] B2*! | 11.264 [10.207–11.398] B2*! |

##### Deep headroom: pattern, MySQL corrected-cursor runs, 10M flat

These are separate sessions from the original deep runs. This table shows only the pattern. Keyset and OFFSET results are in [the separate raw-list section](#raw-list-paging-separate-reference-measurements).

| Profile | Method | Page 50 (ms) | Page 100 (ms) | Page 500 (ms) |
| --- | --- | --- | --- | --- |
| plain | pattern | 1.503 [1.175–1.636] B2*! | 1.720 [1.536–2.087] B2*! | 1.778 [1.564–1.923] B2*! |
| reservations | pattern | 1.657 [1.429–1.941] B2*! | 1.851 [1.524–2.138] B2*! | 1.628 [1.462–1.652] B2*! |
| grouped | pattern | 10.394 [9.334–11.395] B2*! | 9.564 [8.807–11.187] B2*! | 10.471 [9.550–10.654] B2*! |

##### Deep headroom: grouped representations, all sizes

Original-cursor sessions only. Same declared pattern result, separate sessions, unstable blocks; no supported winner for any page/size comparison. MySQL joined uses the default plan here; the corrected runs are shown separately.

| Records | Page | PostgreSQL joined (ms) | PostgreSQL flat (ms) | MySQL joined (ms) | MySQL flat (ms) | OpenSearch index (ms) | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 100000 | 50 | 5.151 [4.782–6.367] B2*! | 5.805 [4.374–10.075] B2*! | 7.877 [7.682–8.520] B2*! | 8.434 [8.288–8.721] B2! | 11.284 [9.778–12.308] B2*! | no supported winner |
| 100000 | 100 | 5.509 [4.077–5.860] B2*! | 4.728 [4.048–5.822] B2*! | 8.978 [7.845–9.318] B2*! | 8.963 [8.195–9.811] B2*! | 10.230 [9.912–10.731] B2! | no supported winner |
| 100000 | 500 | 2.879 [2.705–3.055] B2*! | 2.832 [2.471–3.762] B2*! | 21.485 [19.386–22.422] B2*! | 19.345 [18.503–20.318] B2! | 7.417 [7.216–10.292] B2*! | no supported winner |
| 1000000 | 50 | 6.359 [5.438–7.058] B2*! | 5.889 [5.751–6.111] B2! | 9.242 [8.859–10.330] B2*! | 10.018 [9.474–11.444] B2*! | 10.835 [10.532–12.716] B2*! | no supported winner |
| 1000000 | 100 | 5.895 [5.269–6.399] B2*! | 6.148 [5.345–6.596] B2*! | 11.289 [10.335–12.290] B2*! | 10.664 [9.970–11.509] B2*! | 11.775 [9.798–16.666] B2*! | no supported winner |
| 1000000 | 500 | 5.420 [4.915–5.848] B2*! | 5.378 [4.867–5.862] B2*! | 23.529 [21.866–25.131] B2*! | 23.481 [21.187–24.086] B2*! | 10.929 [8.711–12.054] B2*! | no supported winner |
| 10000000 | 50 | 6.261 [5.534–6.573] B2*! | 5.848 [5.622–6.463] B2*! | 9.957 [8.528–10.198] B2*! | 9.703 [9.305–10.504] B2*! | 11.954 [10.244–12.370] B2*! | no supported winner |
| 10000000 | 100 | 6.011 [5.687–6.780] B2*! | 6.031 [5.203–7.026] B2*! | 11.171 [10.629–11.564] B2! | 12.213 [11.729–12.557] B2! | 12.858 [10.981–17.921] B2*! | no supported winner |
| 10000000 | 500 | 5.839 [5.330–6.165] B2*! | 5.851 [5.703–6.179] B2! | 23.309 [20.718–27.928] B2*! | 24.207 [23.620–24.394] B2! | 11.264 [10.207–11.398] B2*! | no supported winner |

##### Deep headroom: MySQL grouped default versus corrected cursor

The corrected variant retains STRAIGHT_JOIN for early joined priority requests. The measured deep pages use the final stage. Each page/size/layout comparison remains separate.

| Records | Layout | Page | Default cursor (ms) | Corrected cursor (ms) | Outcome |
| --- | --- | --- | --- | --- | --- |
| 100000 | flat | 50 | 8.434 [8.288–8.721] B2! | 8.179 [7.243–8.367] B2*! | no supported winner |
| 100000 | flat | 100 | 8.963 [8.195–9.811] B2*! | 7.214 [6.677–7.832] B2*! | no supported winner |
| 100000 | flat | 500 | 19.345 [18.503–20.318] B2! | 5.243 [4.959–5.457] B2! | no supported winner |
| 100000 | joined | 50 | 7.877 [7.682–8.520] B2*! | 7.685 [7.562–8.093] B2! | no supported winner |
| 100000 | joined | 100 | 8.978 [7.845–9.318] B2*! | 6.666 [6.233–7.008] B2*! | no supported winner |
| 100000 | joined | 500 | 21.485 [19.386–22.422] B2*! | 4.624 [4.398–5.264] B2*! | no supported winner |
| 1000000 | flat | 50 | 10.018 [9.474–11.444] B2*! | 9.656 [9.063–11.730] B2*! | no supported winner |
| 1000000 | flat | 100 | 10.664 [9.970–11.509] B2*! | 9.828 [8.794–10.239] B2*! | no supported winner |
| 1000000 | flat | 500 | 23.481 [21.187–24.086] B2*! | 8.893 [8.446–10.629] B2*! | no supported winner |
| 1000000 | joined | 50 | 9.242 [8.859–10.330] B2*! | 9.320 [8.709–10.626] B2*! | no supported winner |
| 1000000 | joined | 100 | 11.289 [10.335–12.290] B2*! | 9.319 [8.266–9.768] B2*! | no supported winner |
| 1000000 | joined | 500 | 23.529 [21.866–25.131] B2*! | 9.234 [8.623–9.556] B2*! | no supported winner |
| 10000000 | flat | 50 | 9.703 [9.305–10.504] B2*! | 10.394 [9.334–11.395] B2*! | no supported winner |
| 10000000 | flat | 100 | 12.213 [11.729–12.557] B2! | 9.564 [8.807–11.187] B2*! | no supported winner |
| 10000000 | flat | 500 | 24.207 [23.620–24.394] B2! | 10.471 [9.550–10.654] B2*! | no supported winner |
| 10000000 | joined | 50 | 9.957 [8.528–10.198] B2*! | 9.382 [8.589–10.374] B2*! | no supported winner |
| 10000000 | joined | 100 | 11.171 [10.629–11.564] B2! | 9.252 [8.866–11.431] B2*! | no supported winner |
| 10000000 | joined | 500 | 23.309 [20.718–27.928] B2*! | 9.637 [9.147–10.020] B2! | no supported winner |

Deep timings measure the target page only; the preceding traversal is untimed. Do not attribute timing differences between sessions to the rewrite.

##### Unexplained OpenSearch session gap, 10M flat

Shallow page 10 and deep page 50 come from different sessions and depths. Both original and replacement blocks are shown. The cause of the gap is unknown. Longer warm-up is an untested possibility, not an explanation.

| Profile | Block | Shallow page 10 (ms) | Deep page 50 (ms) |
| --- | --- | --- | --- |
| plain | 1 | 8.131 [6.058–8.817] B1*!~ | 2.721 [2.323–3.788] B1*!~ |
| plain | 2 | 8.145 [6.920–9.304] B2*! | 3.393 [2.572–4.098] B2*! |
| reservations | 1 | 10.553 [7.479–14.214] B1*!~ | 2.700 [2.297–5.305] B1*!~ |
| reservations | 2 | 9.789 [7.667–11.362] B2*! | 3.229 [2.356–4.527] B2*! |
| grouped | 1 | 32.693 [25.447–42.067] B1*!~ | 11.550 [10.867–12.956] B1*!~ |
| grouped | 2 | 33.941 [28.650–42.825] B2*! | 11.954 [10.244–12.370] B2*! |

#### Raw-list paging: separate reference measurements

Keyset and OFFSET return raw records in descending order, without stages, reservations or grouping. They are not alternative ways to produce the pattern's results. Their results are included for completeness and to show basic list paging in the same setup.

Do not compare these timings with the pattern tables. Whichever time is lower, they cannot show which method is better or measure the cost of the pattern's extra features. A fair comparison needs another pagination method that returns the same results; we have not tested one yet. Do not use these unstable measurements to rank keyset and OFFSET either. The timing warning and table markers above also apply here.

The profile names identify the matching benchmark cells. Keyset and OFFSET do not apply those profiles' stages, reservations or grouping. Each method and engine ran separately.

##### Raw-list reference: shallow, 10M flat

| Engine | Profile | Method | Page 1 (ms) | Page 2 (ms) | Page 10 (ms) |
| --- | --- | --- | --- | --- | --- |
| PostgreSQL | plain | keyset | 0.785 [0.607–0.929] B2*! | 0.601 [0.582–0.726] B2*! | 0.613 [0.542–0.661] B2*! |
| PostgreSQL | plain | OFFSET | 0.638 [0.616–0.709] B2*! | 0.588 [0.543–0.663] B2*! | 0.563 [0.519–0.626] B2*! |
| PostgreSQL | reservations | keyset | 0.688 [0.580–0.954] B2*! | 0.675 [0.560–0.791] B2*! | 0.609 [0.556–0.669] B2*! |
| PostgreSQL | reservations | OFFSET | 0.657 [0.561–0.671] B2*! | 0.580 [0.543–0.762] B2*! | 0.557 [0.476–0.737] B2*! |
| PostgreSQL | grouped | keyset | 0.711 [0.654–0.947] B2*! | 0.635 [0.601–0.982] B2*! | 0.651 [0.555–0.737] B2*! |
| PostgreSQL | grouped | OFFSET | 0.629 [0.543–0.665] B2*! | 0.583 [0.514–0.652] B2*! | 0.552 [0.529–0.630] B2*! |
| MySQL | plain | keyset | 0.790 [0.771–1.069] B2*! | 0.733 [0.695–1.402] B2*! | 0.818 [0.769–0.845] B2! |
| MySQL | plain | OFFSET | 0.794 [0.644–0.828] B2*! | 0.684 [0.633–0.831] B2*! | 0.744 [0.738–0.882] B2*! |
| MySQL | reservations | keyset | 0.824 [0.721–1.282] B2*! | 0.825 [0.800–0.881] B2! | 0.838 [0.752–0.981] B2*! |
| MySQL | reservations | OFFSET | 0.805 [0.623–1.125] B2*! | 0.693 [0.627–0.812] B2*! | 0.814 [0.695–1.007] B2*! |
| MySQL | grouped | keyset | 0.741 [0.694–1.006] B2*! | 0.685 [0.679–0.740] B2! | 0.836 [0.725–0.944] B2*! |
| MySQL | grouped | OFFSET | 0.885 [0.696–0.968] B2*! | 0.820 [0.713–0.965] B2*! | 0.884 [0.802–1.214] B2*! |
| OpenSearch | plain | keyset | 6.815 [6.240–9.248] B2*! | 7.690 [6.625–11.825] B2*! | 7.905 [7.255–9.993] B2*! |
| OpenSearch | plain | OFFSET | 8.887 [6.727–13.143] B2*! | 10.368 [6.925–13.580] B2*! | 9.250 [8.790–11.700] B2*! |
| OpenSearch | reservations | keyset | 8.010 [6.420–11.225] B2*! | 8.967 [6.893–14.718] B2*! | 8.338 [7.374–11.684] B2*! |
| OpenSearch | reservations | OFFSET | 8.500 [6.546–11.848] B2*! | 8.173 [5.942–9.303] B2*! | 8.307 [7.443–9.920] B2*! |
| OpenSearch | grouped | keyset | 9.238 [8.418–11.744] B2*! | 9.187 [8.589–16.288] B2*! | 8.729 [7.734–13.399] B2*! |
| OpenSearch | grouped | OFFSET | 8.088 [7.734–11.896] B2*! | 7.861 [6.366–10.762] B2*! | 8.177 [7.954–9.034] B2*! |

##### Raw-list reference: Elasticsearch compatibility, grouped 100k

Flat/index layout, pages 1/2/10. This is not a full engine comparison.

| Method | Page 1 (ms) | Page 2 (ms) | Page 10 (ms) |
| --- | --- | --- | --- |
| keyset | 9.060 [7.392–11.953] B2*! | 9.348 [7.131–10.974] B2*! | 10.186 [8.200–10.519] B2*! |
| OFFSET | 8.927 [7.070–10.234] B2*! | 7.352 [6.838–11.540] B2*! | 7.907 [6.739–9.692] B2*! |

##### Raw-list reference: original deep runs, 10M flat

OpenSearch OFFSET page 500 is unsupported under the saved 10,000-row result window; the window was not raised.

| Engine | Profile | Method | Page 50 (ms) | Page 100 (ms) | Page 500 (ms) |
| --- | --- | --- | --- | --- | --- |
| PostgreSQL | plain | keyset | 0.716 [0.616–1.127] B2*! | 0.662 [0.626–0.936] B2*! | 0.670 [0.584–1.034] B2*! |
| PostgreSQL | plain | OFFSET | 0.733 [0.712–0.957] B2*! | 0.988 [0.870–1.127] B2*! | 2.790 [2.645–2.955] B2*! |
| PostgreSQL | reservations | keyset | 0.645 [0.588–0.729] B2*! | 0.607 [0.563–0.668] B2*! | 0.684 [0.601–0.734] B2*! |
| PostgreSQL | reservations | OFFSET | 0.845 [0.745–0.883] B2*! | 1.056 [0.881–1.319] B2*! | 2.395 [2.012–2.578] B2*! |
| PostgreSQL | grouped | keyset | 0.594 [0.568–0.660] B2*! | 0.623 [0.544–0.751] B2*! | 0.573 [0.534–0.687] B2*! |
| PostgreSQL | grouped | OFFSET | 0.733 [0.700–0.794] B2*! | 0.995 [0.956–1.081] B2*! | 2.116 [1.940–2.706] B2*! |
| MySQL | plain | keyset | 1.343 [1.187–1.509] B2*! | 1.525 [1.383–2.150] B2*! | 4.842 [4.011–6.290] B2*! |
| MySQL | plain | OFFSET | 1.110 [0.930–1.686] B2*! | 1.578 [1.535–2.591] B2*! | 4.355 [3.409–5.146] B2*! |
| MySQL | reservations | keyset | 1.278 [1.079–1.484] B2*! | 1.786 [1.402–2.263] B2*! | 4.554 [4.149–5.359] B2*! |
| MySQL | reservations | OFFSET | 1.132 [1.007–1.192] B2*! | 1.569 [1.442–1.774] B2*! | 4.163 [3.647–5.302] B2*! |
| MySQL | grouped | keyset | 1.124 [0.957–1.247] B2*! | 1.750 [1.606–2.315] B2*! | 4.443 [4.193–5.878] B2*! |
| MySQL | grouped | OFFSET | 1.096 [1.020–1.471] B2*! | 1.573 [1.271–2.010] B2*! | 4.168 [3.651–4.621] B2*! |
| OpenSearch | plain | keyset | 3.200 [1.903–4.452] B2*! | 2.845 [2.164–4.671] B2*! | 2.250 [2.127–3.305] B2*! |
| OpenSearch | plain | OFFSET | 6.722 [5.957–8.464] B2*! | 10.653 [9.813–11.438] B2*! | unsupported |
| OpenSearch | reservations | keyset | 3.048 [2.037–5.729] B2*! | 3.218 [1.890–4.756] B2*! | 2.155 [2.057–3.194] B2*! |
| OpenSearch | reservations | OFFSET | 7.339 [6.515–10.107] B2*! | 10.549 [10.234–14.564] B2*! | unsupported |
| OpenSearch | grouped | keyset | 2.727 [2.321–3.169] B2*! | 2.786 [2.303–4.172] B2*! | 2.181 [1.957–2.858] B2*! |
| OpenSearch | grouped | OFFSET | 6.288 [5.616–8.841] B2*! | 9.823 [8.454–13.539] B2*! | unsupported |

##### Raw-list reference: MySQL corrected-cursor deep runs, 10M flat

These are separate sessions from the original deep runs. Keyset has only the cursor rewrite. OFFSET SQL is identical to the original: this is a repeat measurement, not a corrected query.

| Profile | Method | Page 50 (ms) | Page 100 (ms) | Page 500 (ms) |
| --- | --- | --- | --- | --- |
| plain | keyset | 1.346 [1.226–1.465] B2*! | 1.629 [1.485–1.951] B2*! | 1.551 [1.409–1.771] B2*! |
| plain | OFFSET | 1.116 [1.008–1.242] B2*! | 1.663 [1.491–2.084] B2*! | 4.255 [4.042–4.603] B2*! |
| reservations | keyset | 1.606 [1.439–1.740] B2*! | 1.460 [1.163–1.556] B2*! | 1.456 [1.103–1.817] B2*! |
| reservations | OFFSET | 1.112 [1.030–1.232] B2*! | 1.817 [1.442–2.557] B2*! | 4.196 [3.567–5.279] B2*! |
| grouped | keyset | 1.388 [1.232–1.511] B2*! | 1.433 [1.182–1.533] B2*! | 1.351 [1.218–1.560] B2*! |
| grouped | OFFSET | 1.243 [1.167–1.594] B2*! | 1.572 [1.379–1.767] B2*! | 4.256 [3.641–4.561] B2*! |

#### Coverage of these tables and limits

The [same-result comparison earlier in this report](#same-result-timings-cumulative-cost-from-the-first-request) examines four method families under one shared fixed-data result contract.

The tables are not every measurement. Primary-engine per-method tables (pattern, keyset and OFFSET) omit 100k/1M, joined layouts and shallow pages 3–9; the separately labeled Elasticsearch compatibility tables include 100k. Grouped representation tables include all sizes but omit shallow pages 3–9; the priority example additionally shows page 3. There are no deep timings outside pages 50/100/500. Elasticsearch has no other sizes or deep timings. Apart from the search-session comparison, superseded blocks are not shown here.

Raw keyset and OFFSET are checked against their separate raw-record contract. There is no like-for-like seen-set implementation comparison. These observations do not establish that this composition beats another implementation of the same result contract.

Shallow, deep and amendment runs used separate sessions; engines also ran separately. Do not join them into a depth curve or rank engines from small differences. One local VMware setup, one client, warm cache and fixed run order limit generalization. Real network-delay and concurrent-client tests were not performed.

The fixed synthetic data aligns sort_key with record_id, an index-friendly case, and uses limited match rates and adjacent group shapes. Live changes, writes, index maintenance, cold-cache behavior and presentation hydration are outside scope. Protected configuration hashes come from restored snapshots and were not independently rehashed live.

#### Verification and availability

The offline checker validates pinned inventories, recomputes timing statistics and replacement decisions, checks request equivalence under the approved amendments, and matches saved prefixes to expected rows and accepted correctness logs. It also checks quotas, claim/group setup, page sizes, deep-stage attribution, deep exclusions and saved search-window limits. Factual prose includes separately reviewed protocol facts and limitations; it is not all automatically derived.

Byte-size extrema and state summaries are recomputed from saved counters. The checker does not reconstruct and reserialize every token, establish current machine configuration, or access a database. The token rebuild described above was a separate check, not part of this checker. Interpretations such as no supported winner are judgments about this evidence, not automatic performance proofs.

Apart from the 39 rebuilt tokens linked above, the underlying evidence and harness are not publicly released with this report. Readers cannot independently reproduce the measurements from the public pattern repository alone. A future evidence release needs separate review, a sanitized-copy manifest and stated verification scope. Adopters should validate their own contracts, plans, distributions and transport limits.

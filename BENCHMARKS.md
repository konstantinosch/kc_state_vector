# State-vector pagination: fixed-data benchmark observations

> Fixed-data observations from one local VMware environment. These are completed measurements, not a claim of general query speed.

## What we found

State-vector pagination combines overlapping stages into one scroll. To avoid repeats, it remembers earlier results that a later stage could return again. These are called exclusions. This report tests it on three synthetic feeds: plain, reservations and grouped.

1. **Correct results:** all 34 tested combinations of engine, feed, size and layout matched the reference results. At 100k and 1M records, this covers the whole feed. At 10M, it covers the first 500 pages.
2. **It forgets what it no longer needs:** an exclusion can be removed once no remaining scan can reach it. In the 10M examples, exclusions fall from 100 to 0 by page 10 in the plain and reservations feeds. In the grouped feed, they fall from 200 to 82 by page 5, then stay at 82 through page 10. On each of those pages, 80 are record IDs from 40 groups that earlier stages selected and the final scan has not reached, and 2 are from the group that scan is currently passing.
3. **Measured size:** the largest token on the measured pages was 6,297 bytes. These runs store state as record IDs and have a limited number of earlier results to remember, so this is not a general size limit.
4. **Queries still matter:** the saved MySQL plans show two query problems and their fixes. Neither fix changed the results. The pattern needs well-designed queries; it does not make queries fast.
5. **What this does not show:** these runs do not show that the pattern is faster or better than another method that returns the same results. The timings are supporting observations, not a speed claim. The runs also do not measure how many repeats or missed results the pattern prevents compared with other methods. In the checked results from the large datasets, holding back reserved records does not change the results; only the smaller correctness tests cover cases where it does.

## What was tested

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

## Correctness and its scope

The accepted correctness gate covers 34 cells: 23 full traversals at 100k/1M, including exhaustion, and 11 prefix-only checks through request 500 at 10M. It includes one Elasticsearch compatibility cell: grouped 100k, flat/index layout. Elasticsearch has shallow measurements only and is not a fourth full performance study.

The original reference calculation walks the dataset stage by stage, keeping the selected set and applying quotas, reservations and grouping without pager cursors, tokens or retirement. Later audits reuse that calculation or its saved expected rows; they are not newly independent oracle implementations.

The offline evidence audit for this report rehashes stored expected prefixes, matches measured records to accepted page logs and recounts those logs. That audit does not rerun the full dataset generator, full oracle, adapter controls, database reads or live environment checks. The token check described under "What a token looks like" was separate: it regenerated the three 10M datasets in memory and rebuilt the tokens, but did not rerun the oracle or any database queries. Pinned hashes preserve the accepted evidence for the steps that the audit does not rerun. Fixed-data correctness does not establish a live-view contract.

## Logical state and setup

The largest output token among measured pages is **6,297 B**, with 200 retained exclusion IDs (grouped, 10,000,000 records, page 2). This covers measured pages 1–10 and 50/100/500 in the original and amendment runs, both blocks, and their included engines/layouts. It is not a maximum over intervening pages or arbitrary workloads. Tokens are unsigned JSON; signing, encoding and transport envelopes add bytes.

Each pattern continuation token contains a format version, a plan fingerprint, the current stage, each stage's cursor, selection count and completion status, retained exclusions, pending reservations, and an omission list that stays empty in these runs. Each exclusion contains a record ID and the position used to decide when it can be removed.

For the general ideas, see the specification's [example vector](./kc-state-vector.md#the-vector-as-an-object), [four-stage example](./kc-state-vector.md#how-it-evolves--four-stages-over-five-pages) and [reservations section](./kc-state-vector.md#reservations-for-a-later-stage). These examples use a different token layout from the benchmark and do not show its measured sizes.

### What a token looks like

These examples come from tokens rebuilt after the measurements, using the same pager code and regenerated 10M synthetic data, without a database. They are not copies of token bodies saved during the runs. For pages 1–500 of each feed, all 1,500 rebuilt tokens match the SHA-256 hashes saved in the replacement block of the original deep MySQL flat runs. This checks that the tokens are the same; it does not independently prove that the results are correct. The saved hashes and benchmark code are not public, so readers cannot check these matches themselves. Byte sizes are for the complete unsigned tokens.

#### Plain, page 10: complete token, 315 bytes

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

#### Reservations, page 1: shortened, 3,754 bytes in full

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

#### Grouped, page 10: shortened, 2,774 bytes in full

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

#### All tokens for pages 1–10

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

### Measured state and setup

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

## Query work and plans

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

## Timing evidence: supporting observations only

> Every timing entry is median [min–max] milliseconds, N=5. If any target in a block has (max−min)/median >10%, the entire block is replaced once. The replacement is selected even when still unstable; the original is retained as superseded. Nothing is pooled. At sub-millisecond durations, small absolute jitter can trigger this strict rule.

**Markers in every timing table:** B1/B2 identifies the block; * marks an unstable page; ! marks an unstable block; ~ marks a superseded block. Without ~, the displayed block is selected. A page without * is within the threshold for that block, not proof of general stability.

| Run | Unstable selected blocks / blocks | Unstable selected depths / depths | Superseded blocks |
| --- | --- | --- | --- |
| Original shallow | 102 / 102 | 956 / 1020 | 102 |
| Priority corrected | 3 / 3 | 30 / 30 | 3 |
| Original deep | 99 / 99 | 277 / 288 | 99 |
| Cursor corrected | 36 / 36 | 104 / 108 | 36 |

Every selected block is unstable. Given this variability and the separate sessions, the representation comparisons support no timing winner. No engine ranking, speed ratio or median difference is reported. Full original/replacement summaries are not published; the tables below are selected views.

### Shallow: pattern, 10M flat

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

### Shallow: grouped representations, all sizes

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

### Shallow: MySQL grouped joined, default versus STRAIGHT_JOIN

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

### Shallow: Elasticsearch compatibility only, grouped 100k

Flat/index layout, pages 1/2/10. The pattern returns grouped staged selections. Keyset and OFFSET results are in [the separate raw-list section](#raw-list-paging-separate-reference-measurements). This is not a full engine comparison.

| Method | Page 1 (ms) | Page 2 (ms) | Page 10 (ms) |
| --- | --- | --- | --- |
| pattern | 33.762 [26.818–48.093] B2*! | 34.832 [29.670–52.261] B2*! | 29.037 [22.690–33.712] B2*! |

### Deep headroom: pattern, original runs, 10M flat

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

### Deep headroom: pattern, MySQL corrected-cursor runs, 10M flat

These are separate sessions from the original deep runs. This table shows only the pattern. Keyset and OFFSET results are in [the separate raw-list section](#raw-list-paging-separate-reference-measurements).

| Profile | Method | Page 50 (ms) | Page 100 (ms) | Page 500 (ms) |
| --- | --- | --- | --- | --- |
| plain | pattern | 1.503 [1.175–1.636] B2*! | 1.720 [1.536–2.087] B2*! | 1.778 [1.564–1.923] B2*! |
| reservations | pattern | 1.657 [1.429–1.941] B2*! | 1.851 [1.524–2.138] B2*! | 1.628 [1.462–1.652] B2*! |
| grouped | pattern | 10.394 [9.334–11.395] B2*! | 9.564 [8.807–11.187] B2*! | 10.471 [9.550–10.654] B2*! |

### Deep headroom: grouped representations, all sizes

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

### Deep headroom: MySQL grouped default versus corrected cursor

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

### Unexplained OpenSearch session gap, 10M flat

Shallow page 10 and deep page 50 come from different sessions and depths. Both original and replacement blocks are shown. The cause of the gap is unknown. Longer warm-up is an untested possibility, not an explanation.

| Profile | Block | Shallow page 10 (ms) | Deep page 50 (ms) |
| --- | --- | --- | --- |
| plain | 1 | 8.131 [6.058–8.817] B1*!~ | 2.721 [2.323–3.788] B1*!~ |
| plain | 2 | 8.145 [6.920–9.304] B2*! | 3.393 [2.572–4.098] B2*! |
| reservations | 1 | 10.553 [7.479–14.214] B1*!~ | 2.700 [2.297–5.305] B1*!~ |
| reservations | 2 | 9.789 [7.667–11.362] B2*! | 3.229 [2.356–4.527] B2*! |
| grouped | 1 | 32.693 [25.447–42.067] B1*!~ | 11.550 [10.867–12.956] B1*!~ |
| grouped | 2 | 33.941 [28.650–42.825] B2*! | 11.954 [10.244–12.370] B2*! |

## Raw-list paging: separate reference measurements

Keyset and OFFSET return raw records in descending order, without stages, reservations or grouping. They are not alternative ways to produce the pattern's results. Their results are included for completeness and to show basic list paging in the same setup.

Do not compare these timings with the pattern tables. Whichever time is lower, they cannot show which method is better or measure the cost of the pattern's extra features. A fair comparison needs another pagination method that returns the same results; we have not tested one yet. Do not use these unstable measurements to rank keyset and OFFSET either. The timing warning and table markers above also apply here.

The profile names identify the matching benchmark cells. Keyset and OFFSET do not apply those profiles' stages, reservations or grouping. Each method and engine ran separately.

### Raw-list reference: shallow, 10M flat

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

### Raw-list reference: Elasticsearch compatibility, grouped 100k

Flat/index layout, pages 1/2/10. This is not a full engine comparison.

| Method | Page 1 (ms) | Page 2 (ms) | Page 10 (ms) |
| --- | --- | --- | --- |
| keyset | 9.060 [7.392–11.953] B2*! | 9.348 [7.131–10.974] B2*! | 10.186 [8.200–10.519] B2*! |
| OFFSET | 8.927 [7.070–10.234] B2*! | 7.352 [6.838–11.540] B2*! | 7.907 [6.739–9.692] B2*! |

### Raw-list reference: original deep runs, 10M flat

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

### Raw-list reference: MySQL corrected-cursor deep runs, 10M flat

These are separate sessions from the original deep runs. Keyset has only the cursor rewrite. OFFSET SQL is identical to the original: this is a repeat measurement, not a corrected query.

| Profile | Method | Page 50 (ms) | Page 100 (ms) | Page 500 (ms) |
| --- | --- | --- | --- | --- |
| plain | keyset | 1.346 [1.226–1.465] B2*! | 1.629 [1.485–1.951] B2*! | 1.551 [1.409–1.771] B2*! |
| plain | OFFSET | 1.116 [1.008–1.242] B2*! | 1.663 [1.491–2.084] B2*! | 4.255 [4.042–4.603] B2*! |
| reservations | keyset | 1.606 [1.439–1.740] B2*! | 1.460 [1.163–1.556] B2*! | 1.456 [1.103–1.817] B2*! |
| reservations | OFFSET | 1.112 [1.030–1.232] B2*! | 1.817 [1.442–2.557] B2*! | 4.196 [3.567–5.279] B2*! |
| grouped | keyset | 1.388 [1.232–1.511] B2*! | 1.433 [1.182–1.533] B2*! | 1.351 [1.218–1.560] B2*! |
| grouped | OFFSET | 1.243 [1.167–1.594] B2*! | 1.572 [1.379–1.767] B2*! | 4.256 [3.641–4.561] B2*! |

## Coverage of these tables and limits

The tables are not every measurement. Primary-engine per-method tables (pattern, keyset and OFFSET) omit 100k/1M, joined layouts and shallow pages 3–9; the separately labeled Elasticsearch compatibility tables include 100k. Grouped representation tables include all sizes but omit shallow pages 3–9; the priority example additionally shows page 3. There are no deep timings outside pages 50/100/500. Elasticsearch has no other sizes or deep timings. Apart from the search-session comparison, superseded blocks are not shown here.

Raw keyset and OFFSET are checked against their separate raw-record contract. There is no like-for-like seen-set implementation comparison. These observations do not establish that this composition beats another implementation of the same result contract.

Shallow, deep and amendment runs used separate sessions; engines also ran separately. Do not join them into a depth curve or rank engines from small differences. One local VMware setup, one client, warm cache and fixed run order limit generalization. Real network-delay and concurrent-client tests were not performed.

The fixed synthetic data aligns sort_key with record_id, an index-friendly case, and uses limited match rates and adjacent group shapes. Live changes, writes, index maintenance, cold-cache behavior and presentation hydration are outside scope. Protected configuration hashes come from restored snapshots and were not independently rehashed live.

## Verification and availability

The offline checker validates pinned inventories, recomputes timing statistics and replacement decisions, checks request equivalence under the approved amendments, and matches saved prefixes to expected rows and accepted correctness logs. It also checks quotas, claim/group setup, page sizes, deep-stage attribution, deep exclusions and saved search-window limits. Factual prose includes separately reviewed protocol facts and limitations; it is not all automatically derived.

Byte-size extrema and state summaries are recomputed from saved counters. The checker does not reconstruct and reserialize every token, establish current machine configuration, or access a database. The token rebuild described above was a separate check, not part of this checker. Interpretations such as no supported winner are judgments about this evidence, not automatic performance proofs.

Apart from the 39 rebuilt tokens linked above, the underlying evidence and harness are not publicly released with this report. Readers cannot independently reproduce the measurements from the public pattern repository alone. A future evidence release needs separate review, a sanitized-copy manifest and stated verification scope. Adopters should validate their own contracts, plans, distributions and transport limits.

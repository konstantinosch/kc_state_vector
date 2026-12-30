# Page 2 is where it breaks: paginating a feed built from overlapping queries

> Published on [dev.to](https://dev.to/konstantinos_chantzis/page-2-is-where-it-breaks-paginating-a-feed-built-from-overlapping-queries-2g4e) on 2026-12-20. AI-assisted, as marked there.

*Keyset pagination handles one ordered query. Here's what I added when one page is filled by several queries that can return the same rows.*

I was building a feed. The first couple of rows on each page come from a priority query, and the rest of the page is filled from a broader query over all items. The two overlap: a priority item is also an "all items" item.

Page 1 is easy. Page 2 is where it breaks.

## The problem in five rows

Take items #48 to #52, sorted by `(sort_key, id)` descending. The priority category holds #51, #49 and #48, but the priority stage only gets two slots. A page holds three rows.

| Page | Rows | How the page is filled |
| --- | --- | --- |
| 1 | #51, #49, #52 | Priority serves its two slots. The all-items scan starts at #52 and fills the third. |
| 2 | #50, #48 | The scan resumes below #52. It skips #51, serves #50, skips #49, then serves #48. |

On page 2 the broad scan reaches rows that already appeared in the priority section. The obvious fixes both go wrong:

- **Do nothing.** #51 and #49 show up twice.
- **Exclude the priority category from the broad scan.** No repeats, but #48 disappears. It is in the priority category, yet it never got a priority slot, so nobody serves it.

What the broad scan actually needs to skip is the IDs that the priority stage *served*, not the category it chose from. A plain keyset cursor doesn't carry that.

## The state vector

The fix is to carry a little more state than a cursor. After each page, I keep:

| State | Why |
| --- | --- |
| Current stage and which stages are done | Know which source runs next, and which can still return a given row |
| A consumed cursor per source | Resume after the last row the scan actually reached, including rows it skipped |
| Explicit IDs (with positions) served by earlier stages | Skip them when a later scan reaches them |
| Selected count per stage with a quota | Stop the priority stage after two *served* rows, not after two rows read |

After page 1 in the example, the vector says: priority is done, the all-items scan is at #52, and it still has to skip #51 and #49.

The part I like is that this list doesn't have to grow forever. Once the broad scan passes #51, nothing that remains can return #51 again, so its entry can go. That's the difference from a "seen set" that keeps every ID you've ever served.

In a longer example with four stages over five pages, the explicit skip list goes 4, 5, 5, 3, 0 while 20 rows are served. A seen set would be holding all 20 at the end. (Cursors, counters and anything else in the vector are separate from that count, and an empty skip list doesn't mean the source is exhausted.)

## The page loop

Roughly, for the simple staged case:

```plaintext
load and validate the vector
while the page has room and a stage remains and the candidate budget isn't spent:
    if this stage's quota is spent: mark it done, move on
    read the next ordered candidate (or proof the source is exhausted)
    if exhausted: mark the stage done, move on
    advance this source's consumed cursor
    if the candidate isn't excluded by an earlier selection:
        add it to the page, count it for the stage
        remember its ID if a remaining scan could still reach it
    drop exclusions that no remaining scan can reach any more
return the page and the next vector (or "end" if every stage is done)
```

A few details matter more than they look:

- The cursor advances over skipped rows too. Otherwise you re-read them on every page.
- Decide whether the current candidate is a duplicate *before* retiring its exclusion. Reaching an excluded position doesn't make that row safe to emit.
- A scan limit can produce a short or even empty page that still has a continuation. Only proven exhaustion ends a stage.
- If a read is incomplete, throw away the tentative page instead of advancing a cursor you can't vouch for.

## What it looks like in Postgres

The last stage resumes from its cursor and applies whatever exclusions are still alive. With an index on `(sort_key DESC, id DESC)` and labels stored on the row:

```sql
SELECT id, sort_key
FROM items
WHERE seq <= 9000                              -- visibility anchor for this scroll
  AND (sort_key, id) < (92, 'y')               -- the cursor
  AND id <> ALL ('{d,e,w}')                    -- IDs still ahead of the cursor
  AND NOT (labels && '{red,blue}')             -- a category exclusion, read from the row
ORDER BY sort_key DESC, id DESC
LIMIT 4;
```

A B-tree finds what *is* there; it can't seek to "everything except these". So the exclusions are filters on the rows the range scan reads, and a short, pruned ID list keeps that cheap. If the planner uses the ordered index scan, `LIMIT` can stop early, but it may read a run of rejected rows first. Check `EXPLAIN (ANALYZE, BUFFERS)` on real data rather than trusting the `LIMIT`.

If the category lives in a separate table, `NOT EXISTS` is the anti-join to reach for. Avoid `NOT IN (subquery)` here because of its NULL semantics. Postgres 19 can turn eligible `NOT IN` clauses into anti-joins when NULLs can't appear, but that doesn't change what `NOT IN` means.

## Benchmarks, honestly

I compared this against other ways of returning the *same* grouped pages: window-function queries, a "head check" approach, and session-prepared lists, on Postgres and MySQL with fixed synthetic data.

- With small quotas (60/40), the vector had the lowest Postgres medians at the depths I measured.
- With larger quotas (600/400), it still led on page 1, but a query-based approach was faster from page 3 on, and prepared lists crossed below it too.

So it isn't a universal win. Its real advantages are that it can resume each stage incrementally, and that the fully client-held version needs no session store. The cost is that the token carries explicit IDs and gets bigger. The [benchmark write-up](https://github.com/konstantinosch/kc_state_vector/blob/main/BENCHMARKS.md) has the query plans, token sizes and the limits of what one synthetic dataset can show.

## When not to use it

- One ordered, ungrouped query needs only a keyset cursor.
- If relevance or sort keys change under you, you need a stable view (a snapshot, versioned reads or a materialized result). The vector doesn't freeze data.
- Totals and "jump to page 40" need separate mechanisms.
- If the overlap state can't fit your token or memory budget, exact mode should fail loudly instead of evicting entries and quietly repeating rows.

## Where the vector lives

The client can carry it as a signed token, the server can keep it behind a handle, or you can start inline and spill to the server once it gets too big. Only the fully client-held version avoids an application session store, and none of them grant access by themselves, so recheck permissions when you load the rows.

## More

The full pattern covers reservations for later stages, grouped results (one row per group), placement protocols and a Python reference model with an independent oracle:

- Write-up: https://github.com/konstantinosch/kc_state_vector/blob/main/kc-state-vector.md
- Repo: https://github.com/konstantinosch/kc_state_vector

Run `python -m reference --example core --page-size 3` for the five-row example above.

I'd like to hear how other people handle this in Postgres. Have you done it with a single query using `UNION ALL` and `NOT EXISTS`, and where did that stop working for you?

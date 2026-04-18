Source: `src/test/regress/regression.diffs` from a `make check-world` run on PostgreSQL master with pg_pathcheck enabled via `TEMP_CONFIG`. The file contained **4488 pg_pathcheck warnings** in-line with regression test output. This document groups those warnings into structural patterns and links each pattern to a probable planner code path.

## Method

Every pg_pathcheck event in `regression.diffs` consists of three consecutive `+` lines: `WARNING`, `DETAIL`, and `HINT`. All 4488 events were parsed into `(detection-kind, tag, source-field, target-rel, pathlist-signature, triggering-query)` tuples. Each triggering query was tagged with a set of structural features (`JOIN`, `ORDER BY`, `set-op`, `IN-subquery`, `VALUES`, `system-catalog`, …). The result is a cross-classification of pathlist signatures against query features, which exposes the tight coupling between each signature and a single query family.

## Patterns found

| Pattern | Signature | Events | Typical rel(s) | Query shape |
|---|---|---:|---|---|
| **A** | `ProjectionPath → SeqScan*` | 1628 | `{pg_authid}`, `{c,i}`, `{c,unnamed_subquery}`, `{pol}` | single base rel, `SELECT … ORDER BY`, usually over a pg_catalog table |
| **B** | `ProjectionPath → UNDEF(…)*` | 726 | `{r}`, `{c,a}`, `{fdw,d,…}` | same as A, but the freed slot holds non-Node garbage |
| **C** | `HashPath / NestPath → UNDEF(…)*` | 519 | `{p,pr}` (dominant), assorted join rels | two-way join between pg_catalog tables, often `ORDER BY` |
| **D** | `ProjectionPath → BitmapHeapScan*` | 279 | `{pol}` (190), `{c,i}` (61) | single rel with a usable index; bitmap plan chosen |
| **E** | `AggPath → SeqScan*` | 73 | `(unknown)` upper rels | `GROUP BY` over catalog |
| **F** | `ProjectionPath → Result*` | 182 | `{c, unnamed_subquery}` — all 182 events | `WHERE x IN (SELECT … UNION ALL VALUES (…))` |
| **G** | *parent mismatch* (empty DETAIL signature) | 908 | `{p,pr}` 325, `{pol}` 188, `{c,unnamed_subquery}` 173 | joins where the slot has been claimed by a Path of a different rel |

Coverage: the seven patterns above account for 4315 out of 4488 events (~96%).

## Cross-tabulation: top signatures × query features

| signature | sys-catalog | JOIN | ORDER BY | IN-subquery | set-op | VALUES |
|---|---:|---:|---:|---:|---:|---:|
| `ProjectionPath → SeqScan*` | 1580 | 13 | 1157 | 332 | 324 | 324 |
| empty sig (parent mismatch, G) | 816 | 388 | 663 | 189 | 173 | 173 |
| `ProjectionPath → UNDEF(…)*` | 699 | 237 | 462 | 3 | 0 | 0 |
| `HashPath → UNDEF(…)*` | 325 | 328 | 330 | 1 | 0 | 0 |
| `ProjectionPath → BitmapHeapScan*` | 259 | 0 | 274 | 2 | 2 | 2 |
| `NestPath → UNDEF(…)*` | 183 | 187 | 188 | 0 | 0 | 0 |
| `ProjectionPath → Result*` | 182 | 0 | 0 | 182 | 182 | 182 |
| `AggPath → SeqScan*` | 0 | 10 | 66 | 0 | 2 | 0 |

Two things jump out of this table:

1. **`T_ProjectionPath` sits at position `[0]` in every pattern except C, E, G** — a clear fingerprint of `apply_scanjoin_target_to_paths()` wrapping existing paths with a new projection target. The old wrapped path is what gets freed and leaves a ghost at `[1]`.
2. **Pattern F (`ProjectionPath → Result*`) is a single query family, appearing 182 times on a single rel shape.** That is a narrow, actionable fingerprint — almost certainly one code path to fix.

## Per-pattern interpretation

### A + B + D — Single-rel `ProjectionPath` wrapper

```
rel->pathlist = [ T_ProjectionPath,  <freed/reused slot> ]
                     ^                       ^
                     new wrapper             old cheapest_total_path
```

This is `apply_scanjoin_target_to_paths()`'s base-rel branch. The function takes each base rel's existing paths, wraps them in a new `ProjectionPath` with the upper target, and calls `add_path()`. `add_path()` frees the dominated old path; the new ProjectionPath survives at `[0]`; but the pathlist entry pointing at the old path is not always removed in the same pass.

→ Look at `apply_scanjoin_target_to_paths()` in `src/backend/optimizer/plan/planner.c`, specifically the non-partitioned branch and its interaction with `add_path_precheck()` / `add_path()`.

The difference between A (`SeqScan`), B (`UNDEF`), and D (`BitmapHeapScan`) is just what happened to land in the freed slot — SeqScan and BitmapHeapScan are the two 128-byte Plan nodes allocated right after by `create_plan()`; `UNDEF` means a non-Node allocation reused the chunk. Same bug, three visual manifestations.

### C + G — Join rel (`{p, pr}`, `{c, i}`, …)

```
joinrel->pathlist = [ T_HashPath,  <freed/reused> ]
```

The same `apply_scanjoin_target_to_paths()` call, but for join rels. Pattern G (parent mismatch) tells us that the freed slot sometimes gets re-claimed by a valid `Path` belonging to a *different* rel entirely — which passes the NodeTag check but fails the parent-identity check. That is more serious aliasing than raw use-after-free.

→ Same code location as A/B/D, but worth tracing with a join test case because parent-mismatch diagnostics are more precise.

### E — `AggPath → SeqScan*`

Upper-rel pattern — the owning rel has relids `(unknown)` (empty), indicating an `UPPERREL_GROUP_AGG`. The `AggPath` is the new grouping path; the dead slot is what the upper rel held before grouping-target application.

→ Look at the grouping branch of `apply_scanjoin_target_to_paths()` and `adjust_paths_for_srfs()` — either could leave ghosts.

### F — `ProjectionPath → Result*`, exclusively on `{c, unnamed_subquery}`

All 182 events fire on the same query family from psql's `/* Get foreign keys referencing this table */`:

```sql
SELECT …
FROM pg_constraint c
WHERE confrelid IN (
    SELECT pg_partition_ancestors(…)
    UNION ALL
    VALUES ('x'::regclass)
)
```

The `VALUES` arm of the `UNION ALL` becomes a `Result` plan. The fact that the dead slot is reliably a `T_Result` (not SeqScan or UNDEF) means the `Result` plan always gets allocated at the same 128-byte slot — which means the freed Path and the new Result are created in very close succession. That points at **subquery-pullup machinery for VALUES inside a set-op inside an IN-subquery**.

→ Look at `pull_up_sublinks` / `convert_ANY_sublink_to_join` / `pull_up_simple_values`, specifically the path where a VALUES leg of a UNION ALL is pulled up while its parent path is replaced.

### G — parent-mismatch family

```
expected parent = {orders}        actual parent = {another rel}
```

908 hits. Spot checks of the target-rel / claimed-rel pairs suggest **upper-rel paths ending up in base-rel pathlists** (the scanjoin-target pattern), plus a handful where two join rels swap slots. The high count means aliasing is roughly as common as raw tag corruption in this dataset.

## Rel-diversity per signature

| Signature | Distinct target rels | Top rel(s) |
|---|---:|---|
| `ProjectionPath → SeqScan*` | 33 | `{pg_authid}` 521; `{c,i}` 430; `{c,unnamed_subquery}` 324; `{pol}` 181 |
| `ProjectionPath → UNDEF*` | 23 | `{r}` 441; `{c,a}` 231; `{fdw,d,unnamed_join}` 14 |
| `HashPath → UNDEF*` | 5 | `{p,pr}` 325 (98.2%) |
| `ProjectionPath → BitmapHeapScan*` | 9 | `{pol}` 190; `{c,i}` 61 |
| `NestPath → UNDEF*` | 4 | `{p,pr}` 183 (98.4%) |
| `ProjectionPath → Result*` | 1 | `{c, unnamed_subquery}` 182 (100%) |
| `AggPath → SeqScan*` | 2 | `(unknown)` 71; `{unnamed_subquery, unnamed_subquery}` 2 |

Patterns C (HashPath/NestPath → UNDEF) and F (ProjectionPath → Result) are essentially single-query fingerprints. Patterns A and B are spread across many catalog tables, which is what we would expect if the underlying bug lives in the generic `apply_scanjoin_target_to_paths()` codepath.

## Ranked debugging order

From smallest reproducer to largest:

1. **Pattern F** — 182 hits, all one query family, almost surely one line to fix in VALUES / UNION ALL pullup. Smallest surface, most damning fingerprint. Start here.
2. **Pattern G (parent-mismatch) on `{p, pr}`** — 325 hits, all the same join query. Good second target because the parent-mismatch diagnostic gives a precise wrong-owner signal rather than just "something is bad here".
3. **Patterns A + B + D** — 2633 hits, all point at `apply_scanjoin_target_to_paths()`'s base-rel branch. Largest single source; also the most discussed in the hackers thread.
4. **Pattern C** — 519 hits, join-rel branch of the same function.
5. **Pattern E** — 73 hits, grouping branch. Smallest blast area.

## Suggested reproducers

- **Pattern F:** psql's `\d` on a partitioned table with foreign keys (full query in `regression.diffs` near the first `{c, unnamed_subquery}` finding — grep for `Get foreign keys referencing this table`).
- **Pattern C / G:** psql's `\d` on any published table (grep for `Get publications that exclude this table`).
- **Pattern A:** `SELECT … FROM pg_policy … ORDER BY …;` — any catalog-listing psql command.
- **Pattern E:** `SELECT count(*) FROM pg_class GROUP BY relkind ORDER BY 1;`.

## Notes on parsing

The "empty DETAIL signature" bucket (908 events) is the parent-mismatch variant whose DETAIL line is `path T_X claims rel {…}` rather than `pathlist contents: …`. My initial parser keyed off `contents:`; a follow-up parse against the parent-mismatch shape confirmed the rel labels and query tags match a distinct but highly-concentrated family (pattern G above).

Pattern F's single-query dominance is an artefact of that one query being exercised repeatedly by the psql regression tests. In a broader dataset — such as a production CI that also exercises application queries — we should expect Pattern F's variants to spread more widely.

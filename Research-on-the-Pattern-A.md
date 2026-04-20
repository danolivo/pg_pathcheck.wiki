# Dangling pointers in `create_ordered_paths`: a pointer-sharing bug

**Date:** 2026-04-20
**Reproducer:** `EXPLAIN` on a simple catalog query with `ORDER BY` and an aliased projection.
**Fix site:** `src/backend/optimizer/plan/planner.c`, `create_ordered_paths()`.
**Signatures cleared:** pg_pathcheck Pattern A/B/D (pathlist `[T_ProjectionPath, <garbage>]`) for single-base-rel `ORDER BY` queries.

## The reproducer

```sql
DROP TYPE IF EXISTS insenum CASCADE;
CREATE TYPE insenum AS enum ('L1', 'L2');

-- Triggers the warning:
EXPLAIN (COSTS OFF)
SELECT enumlabel,
  CASE WHEN enumsortorder > 20 THEN NULL ELSE enumsortorder END AS so
FROM pg_enum
WHERE enumtypid = 'insenum'::regtype
ORDER BY enumsortorder;
```

pg_pathcheck reports:

```
WARNING:  pg_pathcheck: dangling pointer at pathlist[1], rel {pg_enum}
          (create_upper_paths input, stage UPPERREL_ORDERED)
DETAIL:   invalid NodeTag UNDEF(1634038371);
          pathlist contents: [0] T_ProjectionPath; [1] UNDEF(1634038371) INVALID
```

`UNDEF(1634038371)` is `0x61656263` — the ASCII bytes `"aebc"`. That is, a string allocation has recycled the chunk that used to hold a Path.

Dropping the `AS so` alias eliminates the warning. The plan shapes for the two cases look almost identical:

| Query | Sort Key |
|---|---|
| with `AS so` | `enumsortorder` |
| without `AS so` | `(CASE WHEN enumsortorder > 20 THEN NULL ELSE enumsortorder END)` |

## Why the alias matters

PostgreSQL derives an implicit output-column name for an un-aliased expression. For a `CASE` whose `ELSE` is a bare `ColumnRef`, that implicit name is the underlying column — `enumsortorder` in this case. So:

- **Without `AS so`:** the SELECT list has a column implicitly named `enumsortorder` (the CASE). `ORDER BY enumsortorder` resolves to the SELECT list item by name — i.e. to the CASE expression. The scan-join target, sort-input target, and final target are all the same.
- **With `AS so`:** the second SELECT column is renamed to `so`. `ORDER BY enumsortorder` no longer matches anything in the SELECT list and falls through to the underlying `pg_enum.enumsortorder` column. The sort must have `enumsortorder` in its input, but the final output must not. `sort_input_target ≠ final_target`.

This `sort_input_target ≠ final_target` asymmetry is what pushes `create_ordered_paths` into the buggy code path.

## Narrowing with pg_pathcheck hooks

The extension carries four tripwires, in order of firing:

| Hook | Fires at |
|---|---|
| `set_rel_pathlist_hook` | end of `set_*_pathlist()` for each base rel |
| `set_join_pathlist_hook` | end of `populate_joinrel_with_paths()` |
| `create_upper_paths_hook` | end of each `UPPERREL_*` stage |
| `planner_shutdown_hook` | end of planning |

With `pg_pathcheck.elevel = 'error'` set and the reproducer re-run, only the `create_upper_paths_hook` tripwire fired, at stage `UPPERREL_ORDERED`, on the *input* side. The base rel was clean at `set_rel_pathlist_hook` time. Nothing between `set_rel_pathlist_hook` and `create_upper_paths_hook(UPPERREL_ORDERED)` touches `pg_enum->pathlist` except `apply_scanjoin_target_to_paths()` and `create_ordered_paths()`. By inspecting the pathlist before and after `apply_scanjoin_target_to_paths`:

- **Before:** `pathlist = [T_Path(SeqScan), T_IndexPath]` — both valid.
- **After:** `pathlist = [T_ProjectionPath, T_ProjectionPath]` — in-place wrap of both paths, both valid.

So `apply_scanjoin_target_to_paths` is clean. The damage is inside `create_ordered_paths`.

## The mechanism — pointer sharing between rels

Relevant code (pre-fix), `create_ordered_paths` at planner.c:5474:

```c
foreach(lc, input_rel->pathlist)
{
    Path *input_path = (Path *) lfirst(lc);
    Path *sorted_path;

    is_sorted = pathkeys_count_contained_in(root->sort_pathkeys,
                                            input_path->pathkeys, &presorted_keys);
    if (is_sorted)
        sorted_path = input_path;                  /* ← shared pointer */
    else
        sorted_path = create_sort_path(...);

    if (!equal(sorted_path->pathtarget->exprs, target->exprs))
        sorted_path = apply_projection_to_path(root, ordered_rel,
                                               sorted_path, target);

    add_path(ordered_rel, sorted_path);
}
```

For `pg_enum` the two paths in `input_rel->pathlist` are:

- `PP1 = ProjectionPath(SeqScan)` — no pathkeys → `is_sorted = false` → a fresh `SortPath` is built around it. No sharing.
- `PP2 = ProjectionPath(IndexPath)` — the index on `pg_enum_typid_sortorder_index` produces the required ordering → `is_sorted = true` → **`sorted_path = input_path`**, aliasing the `pathlist[1]` slot.

Because `target` (final_target, without `enumsortorder`) differs from `PP2->pathtarget` (sort_input_target, with `enumsortorder`), `apply_projection_to_path` runs. `PP2->pathtype = T_Result`, which `is_projection_capable_path()` accepts, so `apply_projection_to_path` **modifies PP2 in place**:

```c
path->pathtarget = target;
path->startup_cost += ...
path->total_cost += ...
```

Then `add_path(ordered_rel, PP2)` — first entry into `ordered_rel`, added without drama.

**Next iteration** processes `PP1`: `SortPath(PP1)` → wrapped in a fresh `ProjectionPath` for ordered_rel (call it `PP3`). `add_path(ordered_rel, PP3)` runs the dominance check against the already-added `PP2`. On a tiny catalog rel the costs are close; `PP3` frequently dominates. `add_path` then does:

```c
parent_rel->pathlist = foreach_delete_current(ordered_rel->pathlist, p1);
if (!IsA(old_path, IndexPath))
    pfree(old_path);            /* ← pfrees PP2 */
```

`PP2` is a `ProjectionPath`, not an `IndexPath`, so it gets pfree'd. `ordered_rel->pathlist` is cleaned up via `foreach_delete_current`.

**But `input_rel->pathlist[1]` still points at the freed `PP2` chunk.** `add_path` has no knowledge of the sharing; it cleans its own list only. Moments later, a string allocation for upper-rel bookkeeping (the `"aebc"` fragment we see) recycles the chunk, and pg_pathcheck's walker catches the now-impossible NodeTag at the end of the stage.

## Why the unaliased variant is safe

Without `AS so`, `sort_input_target == final_target`. In the `is_sorted` branch, `sorted_path->pathtarget->exprs` already equals `target->exprs`, so `apply_projection_to_path` is **skipped** — the code path that would later create a dominating `PP3` and trigger the pfree never executes. Same latent aliasing, not triggered.

## The fix — option A

Wrap the already-sorted `input_path` in a fresh `ProjectionPath` belonging to `ordered_rel`, so that `add_path()` can dispose of the wrapper without touching `input_rel`:

```c
if (is_sorted)
{
    /* Don't share a pointer with input_rel->pathlist: add_path() may
     * pfree the ordered_rel's path later and corrupt input_rel. */
    Path *wrap_target = input_path;

    if (IsA(wrap_target, ProjectionPath))
        wrap_target = ((ProjectionPath *) wrap_target)->subpath;

    sorted_path = (Path *) create_projection_path(root, ordered_rel,
                                                  wrap_target, target);
}
```

The extra unwrap-before-wrap is necessary because `create_projection_path()` carries its own nested-`ProjectionPath` guard:

```c
if (IsA(subpath, ProjectionPath))
{
    ProjectionPath *subpp = (ProjectionPath *) subpath;
    Assert(subpp->path.parent == rel);       /* ← trips otherwise */
    subpath = subpp->subpath;
}
```

The assertion requires that any stripped outer `ProjectionPath` was built for the same rel we're now building for. When `input_path` is a `ProjectionPath` belonging to `input_rel` and we call with `rel = ordered_rel`, the assertion fails. Stripping ahead of time ensures `create_projection_path` only ever sees the deeper subpath (an IndexPath, SortPath, etc.) and builds a fresh wrapper whose parent is cleanly `ordered_rel`.

The resulting `ordered_rel` ProjectionPath is distinct from anything in `input_rel->pathlist`. `add_path`'s dominance-driven pfree affects only the wrapper, never the shared subpath (which is anyway an `IndexPath`, exempt from pfree per the long-standing add_path rule).

## Verification

After the fix, the reproducer runs silently with `pg_pathcheck.elevel = 'error'`. The plan shape is identical to the pre-fix output:

```
 Sort
   Sort Key: enumsortorder
   ->  Seq Scan on pg_enum
         Filter: (enumtypid = '24577'::oid)
```

The chosen plan doesn't actually use the IndexPath here (Seq Scan wins on cost for two rows), which is consistent with the pre-fix `add_path` behaviour that dominated `PP2` in the first place.

## Broader pattern

This bug is the concrete example behind a large share of pg_pathcheck's **Pattern A / B / D** findings in the regression classification (~2633 of 3580 pathlist-sourced warnings). Any time:

1. a base or join rel's `pathlist` contains paths wrapped by `apply_scanjoin_target_to_paths`, and
2. a downstream upper-rel stage (`create_ordered_paths`, `create_distinct_paths`, `create_window_paths`, …) iterates that pathlist and aliases an entry into its own `pathlist`, and
3. `add_path()` in the upper rel then dominates the aliased entry and pfrees it —

we have the exact shape Pattern A/B/D detects.

## Follow-up work

1. **Audit mirror sites for the same aliasing pattern.** Likely candidates:
   - `create_distinct_paths()` — `sorted_path = input_path` / `presorted_path = input_path` style reuse.
   - `create_window_paths()` — similar sharing.
   - `create_grouping_paths()` — indirect sharing through `cheapest_total_path`.
2. **Re-run `make check-world` with pg_pathcheck loaded** and produce a new classification report. Expectation: Pattern A base-rel ORDER BY findings (the 1628-event bulk of Pattern A) should drop sharply. Any residual pathlist-sourced findings point at the next mirror site.
3. **Consider a defensive invariant in `add_path()`:** `Assert(path->parent == parent_rel)` at entry. Would catch the class of bugs where a path ends up in the wrong rel's pathlist before it has a chance to be aliased further.
4. **Consider detaching `input_rel->pathlist` after it's consumed** by the upper-rel stages. Once `create_ordered_paths` / `create_final_paths` etc. have run, the base rel's pathlist is no longer used for anything that matters; nulling it would remove the aliasing hazard at the invariant level. This is a larger refactor and should be evaluated separately.

## Credit

The investigation chain that got us here:

- pg_pathcheck's `planner_shutdown_hook` walker flagged the pattern originally.
- Staged hooks (`set_rel_pathlist_hook`, `create_upper_paths_hook` with per-stage context) narrowed detection to `UPPERREL_ORDERED` input.
- NodeTag dumps at entry and exit of `apply_scanjoin_target_to_paths` confirmed that function was clean, pushing the hunt into `create_ordered_paths`.
- Reading `create_ordered_paths` with the "shared pointer" lens immediately located the aliasing at `sorted_path = input_path`.

Total time from reproducer to confirmed fix: roughly one afternoon of reading and one one-line patch. Without pg_pathcheck's per-stage hooks, same diagnosis via Valgrind / ASan would likely take an order of magnitude longer on a check-world-scale reproducer.

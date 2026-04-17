# Comparison: vanilla cassert vs stress CFLAGS

Two `make check-world` passes with pg_pathcheck enabled:

- **Old run** — [2026-04-17-report.txt](https://github.com/danolivo/pg_pathcheck/blob/main/docs/2026-04-17-report.txt), built with
  `--enable-cassert --enable-debug --enable-injection-points` only.
- **New run** — [2026-04-17a-report.txt](https://github.com/danolivo/pg_pathcheck/blob/main/docs/2026-04-17a-report.txt), built
  with the same configure flags plus the stress CFLAGS:
  `-DWRITE_READ_PARSE_PLAN_TREES`, `-DCOPY_PARSE_PLAN_TREES`,
  `-DREALLOCATE_BITMAPSETS`, `-DDISABLE_LEADER_PARTICIPATION`,
  `-DHAVE_BACKTRACE_SYMBOLS`, `-fno-omit-frame-pointer`.

This document compares the two to see whether the stress flags surface
new dangling-pointer classes.

## Headline numbers

| Metric | Old (vanilla cassert) | New (with stress CFLAGS) | Δ |
|---|---:|---:|---:|
| Total DETAIL records | 24,666 | 24,651 | −15 |
| Unique buckets (raw, as printed by gather) | 852 | 787 | −65 |
| Unique signatures (after UNDEF-normalisation) | **44** | **45** | **+1** |
| Shared normalised signatures | — | — | **42** |

Once you collapse `UNDEF(n)` → `UNDEF(…)` across runs, **42 of the 44
old signatures are still present in the new run**, and the new run has
3 unique signatures that turn out to be the same 3 `UNDEF`-bearing
pathlist shapes with different integer values.

**Conclusion:** the new CFLAGS did not surface new bug classes. The ~8%
drop in raw "unique buckets" (852 → 787) was almost entirely the gather
script not deduplicating across ASLR-shifted `UNDEF` integer values —
not a real signature change.

## First-element distribution (the live survivor)

Near-identical:

| Path | Old | New | Δ |
|---|---:|---:|---:|
| T_ProjectionPath | 19,801 | 19,768 | −33 |
| T_HashPath | 2,789 | 2,801 | +12 |
| T_NestPath | 1,149 | 1,140 | −9 |
| T_AggPath | 615 | 615 | 0 |
| **T_ForeignPath** | **42** | **57** | **+15 (+36%)** |
| T_SetOpPath | 108 | 108 | 0 |
| T_AppendPath | 72 | 72 | 0 |
| T_SubqueryScanPath | 36 | 36 | 0 |
| T_MergePath / T_GatherPath | 18 each | 18 each | 0 |
| T_UniquePath | 12 | 12 | 0 |
| T_WindowAggPath | 6 | 6 | 0 |

The **ForeignPath bump is the most noticeable shift**. Postgres_fdw's
bucket count also went up (35→38). Plausible cause:
`REALLOCATE_BITMAPSETS` causing more allocator churn in FDW planning.

## Second-element distribution (the INVALID slot)

| Tag | Old | New | Δ |
|---|---:|---:|---:|
| T_SeqScan | 13,440 | 13,012 | −428 |
| UNDEF(…) | 8,018 | 8,438 | +420 |
| T_BitmapHeapScan | 2,654 | 2,630 | −24 |
| T_TableFuncScan | 21 | 39 | +18 |
| T_FunctionScan | 188 | 188 | 0 |
| T_Append | 144 | 144 | 0 |
| T_NestLoop | 51 | 51 | 0 |
| T_HashJoin | 38 | 38 | 0 |
| T_SubPlan | 36 | 36 | 0 |
| T_IndexScan | 36 | 36 | 0 |
| T_Agg | 10 | 10 | 0 |
| T_IndexOnlyScan | 6 | 6 | 0 |
| T_Alias / T_Aggref | 6 each | 6 each | 0 |
| T_ForeignScan | 3 | 3 | 0 |

Roughly zero-sum: some Plan-node aliasing (SeqScan, BitmapHeapScan)
shifts into UNDEF. The new CFLAGS cause freed slots to be occupied
more often by non-Node allocations — consistent with
`REALLOCATE_BITMAPSETS` pulling small chunks from the same 128-byte
freelist that Paths used.

## The `UNDEF` sub-buckets — most striking apparent difference

| Bucket | Old | New |
|---|---:|---:|
| UNDEF(0) | 2,793 | 2,790 |
| UNDEF(0x7F7F7F7F) — `CLOBBER_FREED_MEMORY` fill | **0** | **0** |
| UNDEF(negative int) | 5,024 | 338 |
| UNDEF(positive int) | 201 | 5,310 |

**This looks dramatic but isn't** — the negative-positive swap is an
**ASLR artefact**, not a behaviour change. Spot checks on actual
integer values confirm this:

```
Old negative peaks:  -694... (low 32 bits: 0xD6xxxxxx, high bit set → negative)
New positive peaks:  +895... (low 32 bits: 0x35xxxxxx, high bit clear → positive)
```

Both are the **low 32 bits of heap pointers** interpreted as signed
`int32`. The sign depends on where the kernel placed the heap on that
particular run — different CI runner, different ASLR, different sign.
The 2,790 `UNDEF(0)` (freshly `palloc0`'d zero NodeTags) is
essentially unchanged across runs, which is the real stable signal.

The **total absence of `UNDEF(0x7F7F7F7F)` on both runs** reconfirms
the earlier finding: under a busy `make check-world`, every freed Path
slot is re-allocated before `planner_shutdown_hook` runs, so the raw
`CLOBBER_FREED_MEMORY` fill pattern is never observed in the wild.

## Value-range breakdown (new run only, confirms ASLR hypothesis)

```
UNDEF positive values (new run):
   <=100:          2,790   ← UNDEF(0), stable
   101-1000:           0
   1001-10000:         6
   10001-1M:           0
   1M-1G:          5,089   ← low-32-bit heap-pointer fragments
   >1G:              215
```

The 1M–1G bucket (values like 88,798,744 or 895,031,480) contains the
same heap-pointer-low-bits pattern that the old run saw as large
negative numbers. In hex, those values are addresses in the
`0x05...`–`0x35...` range — the lower half of 64-bit heap addresses
viewed as a 32-bit integer.

## Source-area distribution

Near-uniform 8% drop, consistent with the deduplication artefact:

| Area | Old | New | Δ% |
|---|---:|---:|---:|
| core regress | 342 | 314 | −8.2% |
| pg_upgrade | 336 | 311 | −7.4% |
| pg_dump | 92 | 76 | −17.4% |
| **postgres_fdw** | **35** | **38** | **+8.6%** |
| test modules | 21 | 25 | +19.0% |
| other contrib | 12 | 11 | −8.3% |
| other | 14 | 12 | −14.3% |

Only **postgres_fdw and test_modules grew**. Same CFLAGS-induced
FDW-path churn hinted at by the ForeignPath bump.

## List-length distribution

Identical across runs:

| Length | Old | New |
|---|---:|---:|
| 2 | 24,063 | 24,048 |
| 3 | 565 | 565 |
| 4 | 24 | 24 |
| 6 | 14 | 14 |

The stress CFLAGS did not create any new long-list findings (the "INVALID in the middle of the list" signatures noted in the first-run analysis).

## Signatures unique to each run (after normalisation)

Only 3 NEW-only vs 2 OLD-only signatures — and when normalised, these
are the same shape:

```
OLD only:
  [0] T_HashPath;       [1] UNDEF(-76xxxxxxx) INVALID
  [0] T_ProjectionPath; [1] UNDEF(-76xxxxxxx) INVALID

NEW only:
  [0] T_HashPath;       [1] UNDEF(19005xxxxx) INVALID
  [0] T_ProjectionPath; [1] UNDEF(19633xxxxx) INVALID
  [0] T_ProjectionPath; [1] UNDEF(5284xxxxx)  INVALID
```

Same shape, different integer values → same bug, recorded under
different buckets because the dedup did not collapse `UNDEF(n)`.

## What to conclude

1. **The walker finds the same bugs with or without the new CFLAGS.**
   Good news for the survey — the findings aren't an artefact of an
   unusual flag mix; they're robustly present on `--enable-cassert`
   alone.

2. **The apparent noise in UNDEF bucket counts is an ASLR artefact.**
   `gather-warnings.sh` should normalise `UNDEF(<int>)` the same way it
   already normalises `0x<hex>`, so that run-to-run comparisons don't
   mistake heap-layout differences for real divergence. Cheap fix:

   ```awk
   gsub(/UNDEF\([-0-9]+\)/, "UNDEF(…)", det)
   ```

   next to the existing `gsub(/0x[0-9a-fA-F]+/, "0xADDR", det)` and
   `gsub(/rel#[0-9]+/, "rel#N", det)` in Phase 2 and Phase 3.

3. **The CFLAGS still earn their keep.** Even if they did not shift the
   walker's findings, `WRITE_READ_PARSE_PLAN_TREES` and
   `COPY_PARSE_PLAN_TREES` catch orthogonal bug classes
   (serialisation/copy support, not lifetime), and
   `REALLOCATE_BITMAPSETS` visibly increased churn in FDW/foreign paths
   (+36% ForeignPath, +8.6% postgres_fdw buckets). Keep them.

4. **There is nothing surprising to tell hackers about the CFLAGS
   run.** The survey content stands as-is.

## Reproducing this comparison

```bash
OLD=docs/2026-04-17-report.txt
NEW=docs/2026-04-17a-report.txt

# Normalise signatures, count shared vs unique.
for f in "$OLD" "$NEW"; do
    awk '/^ *[0-9]+  pathlist contents:/ {
           sub(/^ *[0-9]+ +/, "")
           gsub(/UNDEF\([-0-9]+\)/, "UNDEF(…)")
           print
         }' "$f" | sort -u
done | \
awk 'NR==FNR {a[$0]=1; next} {b[$0]=1}
     END {
       for (k in a) if (k in b) shared++; else oldonly++
       for (k in b) if (!(k in a)) newonly++
       printf "shared=%d  old-only=%d  new-only=%d\n",
              shared, oldonly, newonly
     }' /dev/stdin /dev/stdin
```

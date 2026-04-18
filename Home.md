# pg_pathcheck

**pg_pathcheck** is a PostgreSQL debugging extension that walks the planner's final Path tree at the end of every query and flags pointers to freed or corrupt memory. It's intended as a tool for planner hackers, extension authors, and fork maintainers.

This wiki collects raw findings from `make -k check-world` runs and written analyses of the patterns those findings reveal. The [project repository](https://github.com/danolivo/pg_pathcheck) has the source, the CI workflow, and the README.

## Quick links

- [Source](https://github.com/danolivo/pg_pathcheck) · [README](https://github.com/danolivo/pg_pathcheck/blob/main/README.md) · [Issues](https://github.com/danolivo/pg_pathcheck/issues)
- [CI runs](https://github.com/danolivo/pg_pathcheck/actions) (nightly against PG master)
- [pgsql-hackers discussion](https://www.postgresql.org/message-id/adab9758-f346-4263-93af-3e37b7b315b7@gmail.com)

## Run reports

Each row is one complete `make -k check-world` pass against freshly-cloned PostgreSQL master with pg_pathcheck loaded via `shared_preload_libraries` (injected through `TEMP_CONFIG`). **Raw report** is the deduplicated output of `scripts/gather-warnings.sh`. **Analysis** is human commentary on the patterns.

| Date | Extra CFLAGS | Analysis |
|------|--------------|----------|
| 2026-04-17 | cassert only | [[2026%E2%80%9004%E2%80%9017%E2%80%90report%E2%80%90analysis]] |
| 2026-04-17 | + `WRITE_READ_PARSE_PLAN_TREES`, `COPY_PARSE_PLAN_TREES`, `REALLOCATE_BITMAPSETS`, `DISABLE_LEADER_PARTICIPATION` | [[Comparison-2026-04-17]] |
| 2026-04-18 | PG master 2026-04-17 + stress CFLAGS |[[Classification-of-pg_pathcheck-findings-in-regression.diffs]] |

## How a report is produced

1. Fresh clone of PostgreSQL master, configured with `--enable-cassert --enable-debug --enable-injection-points`.
2. pg_pathcheck grafted into `contrib/pg_pathcheck/` and registered in `contrib/Makefile` SUBDIRS.
3. `TEMP_CONFIG=pathcheck.conf make check-world`, where `pathcheck.conf` contains `shared_preload_libraries = 'pg_pathcheck'`.
4. All WARNING / DETAIL lines harvested by `scripts/gather-warnings.sh` from `tmp_check/log/*.log`, `log/postmaster.log`, `results/*.out`, and `*.diffs`.
5. Output is deduplicated across files and published here as a dedicated wiki page.

## How an analysis is written

Once the raw report is in place, the companion **Analysis** page discusses:
- the distribution of pathlist signatures (what type of Path survives vs what type of garbage sits in the freed slot),
- the source-area breakdown (core regress, pg_upgrade, contrib modules, ...),
- any findings that stand out from the baseline,
- hypotheses linking patterns to specific planner code paths.

Where a run is a variant of a previous one (e.g. same master SHA but different CFLAGS), the analysis takes the form of a **Comparison** page that diffs the two.

## Contributing a report from your build

If you run pg_pathcheck against your own PG tree — a fork, a patched master, a build of someone's extension under review — and want to publish the findings, open an [issue](https://github.com/danolivo/pg_pathcheck/issues) with the gathered report attached. I'll create a wiki page for it and cross-link it from the table above.

## Reading guide

- New to the project? Start with the [README](https://github.com/danolivo/pg_pathcheck/blob/main/README.md).
- Want to understand what the findings mean? Read any **Analysis** page — they're written to be followed cold.
- Want the raw data for your own analysis? Every **Report** page has the unprocessed output of the gather script.
- Want the broader context? The [pgsql-hackers thread](https://www.postgresql.org/message-id/adab9758-f346-4263-93af-3e37b7b315b7@gmail.com) discusses what to do about the underlying planner invariant.


# Pattern A

```sql

DROP TYPE IF EXISTS insenum CASCADE;
CREATE TYPE insenum AS enum ('L1', 'L2');

-- No pg_pathcheck warning
EXPLAIN
SELECT enumlabel,
  CASE WHEN enumsortorder > 20 THEN null ELSE enumsortorder END
FROM pg_enum
WHERE enumtypid = 'insenum'::regtype
ORDER BY enumsortorder;

-- pg_pathcheck warning
EXPLAIN (COSTS OFF)
SELECT enumlabel,
  CASE WHEN enumsortorder > 20 THEN null ELSE enumsortorder END AS so
FROM pg_enum
WHERE enumtypid = 'insenum'::regtype
ORDER BY enumsortorder;
```

Result

```
WARNING:  pg_pathcheck: invalid NodeTag T_SeqScan in pathlist, rel {pg_enum}
DETAIL:  pathlist contents: [0] T_ProjectionPath; [1] T_SeqScan INVALID

 Sort
   Sort Key: enumsortorder
   ->  Seq Scan on pg_enum
         Filter: (enumtypid = '16590'::oid)
```

# Pattern C

```sql
EXPLAIN (COSTS OFF)
SELECT conname FROM pg_constraint c WHERE confrelid IN (
  SELECT '1'::oid
    UNION ALL
  (VALUES ('2'::oid))
) ORDER BY 1;
```

Result:

```
WARNING:  pg_pathcheck: invalid NodeTag T_SeqScan in pathlist, rel {c, unnamed_subquery}
DETAIL:  pathlist contents: [0] T_NestPath; [1] T_SeqScan INVALID
HINT:  query: EXPLAIN (COSTS OFF)

 Sort
   Sort Key: c.conname
   ->  Nested Loop Semi Join
         Join Filter: (c.confrelid = ('1'::oid))
         ->  Seq Scan on pg_constraint c
         ->  Append
               ->  Result
               ->  Result
(8 rows)
```

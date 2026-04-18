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
This page includes details on progress made so far in implementing feature of leveraging the order property of btree index when such a column is included as part of Order by in queries along with a limit.

## Feature
Currently, ORCA doesn't consider order property of btree index even when an indexed column is part of order by in queries with limit. Consider below table

```
create table foo (a int, b int, c int) distributed by (a);
create index foo_b on foo using btree(b);
insert into foo select i, i, i from generate_series(1,10000) i;
analyze foo; 

explain select * from foo order by b limit 1;
                                     QUERY PLAN
-------------------------------------------------------------------------------------
 Limit  (cost=0.00..433.81 rows=1 width=12)
   ->  Gather Motion 3:1  (slice1; segments: 3)  (cost=0.00..433.81 rows=1 width=12)
         Merge Key: b
         ->  Limit  (cost=0.00..433.81 rows=1 width=12)
               ->  Sort  (cost=0.00..433.81 rows=3334 width=12)
                     Sort Key: b
                     ->  Seq Scan on foo  (cost=0.00..431.08 rows=3334 width=12)
 Optimizer: Pivotal Optimizer (GPORCA)
(8 rows) 


set optimizer=off;
explain select * from foo order by b limit 1;
                                       QUERY PLAN
-----------------------------------------------------------------------------------------
 Limit  (cost=16.38..16.40 rows=1 width=12)
   ->  Gather Motion 3:1  (slice1; segments: 3)  (cost=16.38..16.46 rows=3 width=12)
         Merge Key: b
         ->  Limit  (cost=16.38..16.42 rows=1 width=12)
               ->  Index Scan using foo_b on foo  (cost=0.16..162.31 rows=3333 width=12)
 Optimizer: Postgres query optimizer
(6 rows) 
```

Planner is using IndexScan instead of SeqScan used by ORCA and skipping the Sort operator therefore making use of btree index's ordering.

Story: https://jira.eng.vmware.com/browse/GPQP-260

## Progress So far
1. Observing that IndexScan getting picked for queries with an index column in predicate, I've seen that `CXformSelect2IndexGet` helping generate alternative and started off to write a similar xform for limit `CXformLimit2IndexGet`. Modified and Utilized one of the helper functions to generate LogicalIndexGet expression `PexprLogicalIndexGet` which also performs few checks to ensure if IndexScan is applicable based on the type of relation and type of index. Had to modify the helper because ORCA assumes IndexScan is only used if an indexed column is present in predicate. Also, because of this ORCA assumption, passed on a dummy predicate with const true. 

2. Modified DXLtoPlanStmt translation for IndexScan node, particularly translated IndexConditions which was always expecting OpExpr or ScalarArrayOpExpr nodes as ORCA expects a predicate for IndexScan.

3. Got working until this part, considered IndexScan and added it as alternative even if one of the columns in order by are part of index columns irrespective of order of columns in order by and index. Written a few regression tests.

4. Setup personal dev pipeline and triggered pipelines. Fixed a couple of failing tests, and then while resolving one of the tests I realized the way I added IndexScan alternative isn't valid.

5. Modified Xform to add IndexScan alternative only when columns in order by match prefix of any of the existing Index columns in that order. 

### Code Changes

https://github.com/greenplum-db/gpdb/compare/main...Sanath97:gpdb:indexscan-for-orderby-on-btreeindex?expand=1


## Remaining work

1. Need to test the latest changes after modifying XForm to properly including IndexScan alternative only when columns match with Index columns prefix.
2. Run unit tests and Retrigger ICW pipeline. Fix issues if any come up.

## Areas to Improve
1. Faced some difficulties initially to understand and trigger unit tests.
2. Getting access to, setting up and running pipelines, fixing pipeline failures.
3. Took time to triage an issue failed while writing code, figured it to be a memory leak issue caused because of missing an AddRef for one of the pointers.

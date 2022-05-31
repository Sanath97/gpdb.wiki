This page includes my understanding of Greenplum Database Architecture, the GPORCA query generation process, and the progress made on the Pre-Unique limit feature.

# GPDB Architecture
Greenplum is a Massively parallel processing database, which means it performs an operation(ex: query execution) using more than one processing unit simultaneously to increase the speed of execution. Greenplum has one master node and multiple segment nodes. Clients only interact and submit queries to the master node and this node will communicate with segments to complete clients' requests. Segment nodes contain the data stored by the user and the master node contains metadata about the Greenplum system. Given a query, master node splits/divides work equally among all the segments, gathers results from all the segments, consolidates them, and presents them to the user. Master and segments are connected by the  Gigabit ethernet to communicate and transfer data.

# GPORCA Architecture
GPORCA is a standalone, modular query optimizer. It can be plugged in and used for any kind of MPP database and not just Greenplum. It uses Data Exchange Language(DXL) to communicate with the database it is connected to. Usage of this language makes the ORCA database independent. Any query submitted to the database is converted to DXL(by Query2DXL converter) which is further used by ORCA to optimize and generate the best DXL plan. This DXL plan is converted to a plan that the database understands(by DXL2Plan converter). These converters are the APIs the plugging in database should write to correctly work with ORCA. Along with Query2DXL and DXL2Plan converter database should also provide APIs to access Metadata as this Metadata is required to understand data distribution across segments to generate the best possible plan. 

## Query Optimization Process

# Progress on Pre-Unique Limit Story
## Understanding the Issue:
Currently, ORCA doesn't apply a Limit before redistributing tuples as per the result of the aggregate(SUM, COUNT, MIN, etc) function. However, planner applies limit before redistributing tuples across segments as per the value of aggregates. Since the query uses LIMIT, it results in better performance to limit the number of tuples to redistribute across the segments to save some time. This feature ensures to generate limit before applying distinct and hence make query perform better.
Below are the planner and Pivotal generated queries,

Planner Query:

```
Limit  (cost=4.48..4.51 rows=1 width=12)
   ->  Gather Motion 3:1  (slice3; segments: 3)  (cost=4.48..4.51 rows=1 width=12)
         ->  Limit  (cost=4.48..4.49 rows=1 width=12)
               ->  HashAggregate  (cost=4.48..4.68 rows=7 width=12)
                     Group Key: (pg_catalog.sum((sum(b.x1))))
                     <b>->  Redistribute Motion 3:3  (slice2; segments: 3)  (cost=4.45..4.48 rows=1 width=12)
                           Hash Key: (pg_catalog.sum((sum(b.x1))))
                           ->  Limit  (cost=4.45..4.46 rows=1 width=12) </b>
                                 ->  HashAggregate  (cost=4.45..4.46 rows=1 width=12)
                                       Group Key: pg_catalog.sum((sum(b.x1)))
                                       ->  HashAggregate  (cost=4.10..4.40 rows=7 width=12)
                                             Group Key: b.x3
                                             ->  Redistribute Motion 3:3  (slice1; segments: 3)  (cost=3.35..3.75 rows=7 width=12)
                                                   Hash Key: b.x3
                                                   ->  HashAggregate  (cost=3.35..3.35 rows=7 width=12)
                                                         Group Key: b.x3
                                                         ->  Seq Scan on bar1 b  (cost=0.00..3.20 rows=7 width=8)
 Optimizer: legacy query optimizer
```

Pivotal Query:
```
Limit  (cost=0.00..431.00 rows=1 width=8)
   ->  Gather Motion 3:1  (slice3; segments: 3)  (cost=0.00..431.00 rows=1 width=8)
         ->  Limit  (cost=0.00..431.00 rows=1 width=8)
               ->  HashAggregate  (cost=0.00..431.00 rows=7 width=8)
                     Group Key: (pg_catalog.sum((sum(x1))))
                    <b> ->  Redistribute Motion 3:3  (slice2; segments: 3)  (cost=0.00..431.00 rows=7 width=8)**_****
                           Hash Key: (pg_catalog.sum((sum(x1)))) </b>
                           ->  HashAggregate  (cost=0.00..431.00 rows=7 width=8)
                                 Group Key: pg_catalog.sum((sum(x1)))
                                 ->  HashAggregate  (cost=0.00..431.00 rows=7 width=8)
                                       Group Key: x3
                                       ->  Redistribute Motion 3:3  (slice1; segments: 3)  (cost=0.00..431.00 rows=7 width=12)
                                             Hash Key: x3
                                             ->  Result  (cost=0.00..431.00 rows=7 width=12)
                                                   ->  HashAggregate  (cost=0.00..431.00 rows=7 width=12)
                                                         Group Key: x3
                                                         ->  Table Scan on bar1  (cost=0.00..431.00 rows=7 width=8)
 Optimizer: PQO version 2.55.12
(18 rows)
```

From the above plans, Planner's plan is Limiting before Redistribution whereas ORCA isn't doing so. This feature should implement LIMITs before distinct so that ORCA's plan is similar to Planners' plan.

## Approaches taken and Progress made:
I tried to understand the best query plan generated from group memo structure after the optimization. In the process of generating best plan for the query from memo, I've looked for the group where could the new Limit Operator go so that plan will be generated before redistribution.  Below is the memo structure after optimization and best plan generated by ORCA.

Memo Structure after optimization:

```
2022-05-31 00:23:23:203501 CDT,THD000,TRACE,"MEMO after optimization (stage 0):
",
2022-05-31 00:23:23:204491 CDT,THD000,TRACE,"
Group 23 (#GExprs: 3):
  0: CLogicalLimit <empty> local [ 9 10 11 ]
  1: CPhysicalLimit <empty> local [ 9 10 11 ]
    Cost Ctxts:
      main ctxt (stage 0)1.0, child ctxts:[1], rows:1.000000 (group), cost: 534.898892
  2: CPhysicalMotionGather(master) [ 23 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1.000000 (group), cost: 534.898922
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [SINGLETON (master) match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:2
    1 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [ANY  EOperatorId: 129  match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:1

Group 22 (#GExprs: 5):
  0: CLogicalGbAgg( Local ) Grp Cols: ["s" (10)][Local], Minimal Grp Cols: ["s" (10)], Generates Duplicates :[ 1 ]  [ 7 8 ]
  1: CPhysicalStreamAgg( Local, multi-stage ) Grp Cols: ["s" (10)], Minimal Grp Cols:["s" (10)], Generates Duplicates :[ 1 ]  [ 7 8 ]
    Cost Ctxts:
      main ctxt (stage 0)1.0, child ctxts:[4], rows:1000.000000 (group), cost: 773.870180
      main ctxt (stage 0)1.1, child ctxts:[3], rows:1000.000000 (group), cost: 782.216846
  2: CPhysicalHashAgg( Local, multi-stage ) Grp Cols: ["s" (10)], Minimal Grp Cols:["s" (10)], Generates Duplicates :[ 1 ]  (High) [ 7 8 ]
    Cost Ctxts:
      main ctxt (stage 0)1.0, child ctxts:[1], rows:1000.000000 (group), cost: 534.848748
      main ctxt (stage 0)1.1, child ctxts:[2], rows:1000.000000 (group), cost: 543.195415
  3: CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "s" (10), nulls colocated ], opfamilies: (1977,1.0), [ 22 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1000.000000 (group), cost: 534.857095
  4: CPhysicalSort  ( (412,1.0), "s" (10), NULLsLast )  [ 22 ]
    Cost Ctxts:
      main ctxt (stage 0)2.0, child ctxts:[0], rows:1000.000000 (group), cost: 534.983813
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [HASHED: [ CScalarIdent "s" (10), nulls colocated ], opfamilies: (1977,1.0), match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:3
    1 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [ANY  EOperatorId: 131  match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:2
    2 (stage 0): (req CTEs: [], req order: [( (412,1.0), "s" (10), NULLsLast )  match: satisfy ], req dist: [HASHED: [ CScalarIdent "s" (10), nulls colocated ], opfamilies: (1977,1.0), match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:4

Group 21 ():
  0: CScalarProjectList [ 20 ]

Group 20 ():
  0: CScalarProjectElement "s" (10) [ 19 ]

Group 19 ():
  0: CScalarAggFunc (sum , Distinct: false , Aggregate Stage: Global) [ 18 3 3 3 ]

Group 18 ():
  0: CScalarValuesList [ 17 ]

Group 17 ():
  0: CScalarIdent "ColRef_0011" (11) [ ]

Group 16 (#GExprs: 5):
  0: CLogicalGbAgg( Local ) Grp Cols: ["x3" (2)][Local], Minimal Grp Cols: ["x3" (2)], Generates Duplicates :[ 1 ]  [ 0 15 ]
  1: CPhysicalStreamAgg( Local, multi-stage ) Grp Cols: ["x3" (2)], Minimal Grp Cols:["x3" (2)], Generates Duplicates :[ 1 ]  [ 0 15 ]
    Cost Ctxts:
      main ctxt (stage 0)1.0, child ctxts:[4], rows:1000000.000000 (group), cost: 725.971350
      main ctxt (stage 0)1.1, child ctxts:[3], rows:1000000.000000 (group), cost: 734.318017
  2: CPhysicalHashAgg( Local, multi-stage ) Grp Cols: ["x3" (2)], Minimal Grp Cols:["x3" (2)], Generates Duplicates :[ 1 ]  (High) [ 0 15 ]
    Cost Ctxts:
      main ctxt (stage 0)1.0, child ctxts:[1], rows:1000000.000000 (group), cost: 486.352000
      main ctxt (stage 0)1.1, child ctxts:[2], rows:1000000.000000 (group), cost: 494.698667
  3: CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "x3" (2), nulls colocated ], opfamilies: (1977,1.0), [ 16 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1000000.000000 (group), cost: 498.872000
  4: CPhysicalSort  ( (97,1.0), "x3" (2), NULLsLast )  [ 16 ]
    Cost Ctxts:
      main ctxt (stage 0)2.0, child ctxts:[0], rows:1000000.000000 (group), cost: 914.973026
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [HASHED: [ CScalarIdent "x3" (2), nulls colocated ], opfamilies: (1977,1.0), match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:3
    1 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [ANY  EOperatorId: 131  match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:2
    2 (stage 0): (req CTEs: [], req order: [( (97,1.0), "x3" (2), NULLsLast )  match: satisfy ], req dist: [HASHED: [ CScalarIdent "x3" (2), nulls colocated ], opfamilies: (1977,1.0), match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:4

Group 15 ():
  0: CScalarProjectList [ 14 ]

Group 14 ():
  0: CScalarProjectElement "ColRef_0011" (11) [ 13 ]

Group 13 ():
  0: CScalarAggFunc (sum , Distinct: false , Aggregate Stage: Local) [ 2 3 3 3 ]

ROOT 
Group 12 (#GExprs: 4):
  0: CLogicalLimit <empty> global [ 9 10 11 ]
  1: CLogicalLimit <empty> global [ 23 10 11 ]
  2: CPhysicalLimit <empty> global [ 23 10 11 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[0], rows:1.000000 (group), cost: 534.898930
  3: CPhysicalLimit <empty> global [ 9 10 11 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[0], rows:1.000000 (group), cost: 534.928711
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [SINGLETON (master) match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:2

Group 11 ():
  0: CScalarConst (1) [ ]

Group 10 ():
  0: CScalarConst (0) [ ]

Group 9 (#GExprs: 7):
  0: CLogicalGbAgg( Global ) Grp Cols: ["s" (10)][Global], Minimal Grp Cols: [], Generates Duplicates :[ 0 ]  [ 7 8 ]
  1: CLogicalGbAgg( Global ) Grp Cols: ["s" (10)][Global], Minimal Grp Cols: ["s" (10)], Generates Duplicates :[ 1 ]  [ 22 8 ]
  2: CPhysicalStreamAgg( Global, multi-stage ) Grp Cols: ["s" (10)], Minimal Grp Cols:["s" (10)], Generates Duplicates :[ 1 ]  [ 22 8 ]
    Cost Ctxts:
      main ctxt (stage 0)1.1, child ctxts:[2], rows:1000.000000 (group), cost: 534.987975
  3: CPhysicalHashAgg( Global, multi-stage ) Grp Cols: ["s" (10)], Minimal Grp Cols:["s" (10)], Generates Duplicates :[ 1 ]  (High) [ 22 8 ]
    Cost Ctxts:
      main ctxt (stage 0)1.1, child ctxts:[0], rows:1000.000000 (group), cost: 534.898889
  4: CPhysicalStreamAgg( Global ) Grp Cols: ["s" (10)], Minimal Grp Cols:["s" (10)], Generates Duplicates :[ 0 ]  [ 7 8 ]
    Cost Ctxts:
      main ctxt (stage 0)1.1, child ctxts:[5], rows:1000.000000 (group), cost: 782.216846
  5: CPhysicalHashAgg( Global ) Grp Cols: ["s" (10)], Minimal Grp Cols:["s" (10)], Generates Duplicates :[ 0 ]  (High) [ 7 8 ]
    Cost Ctxts:
      main ctxt (stage 0)1.1, child ctxts:[0], rows:1000.000000 (group), cost: 542.448163
  6: CPhysicalMotionGather(master) [ 9 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1000.000000 (group), cost: 534.928703
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [SINGLETON (master) match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:6
    1 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [ANY  EOperatorId: 129  match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:3

Group 8 ():
  0: CScalarProjectList [ ]

Group 7 (#GExprs: 9):
  0: CLogicalGbAgg( Global ) Grp Cols: ["x3" (2)][Global], Minimal Grp Cols: [], Generates Duplicates :[ 0 ]  [ 0 6 ]
  1: CLogicalGbAgg( Global ) Grp Cols: ["x3" (2)][Global], Minimal Grp Cols: ["x3" (2)], Generates Duplicates :[ 1 ]  [ 16 21 ]
  2: CPhysicalStreamAgg( Global, multi-stage ) Grp Cols: ["x3" (2)], Minimal Grp Cols:["x3" (2)], Generates Duplicates :[ 1 ]  [ 16 21 ]
    Cost Ctxts:
      main ctxt (stage 0)1.1, child ctxts:[2], rows:1000000.000000 (group), cost: 920.469026
  3: CPhysicalHashAgg( Global, multi-stage ) Grp Cols: ["x3" (2)], Minimal Grp Cols:["x3" (2)], Generates Duplicates :[ 1 ]  (High) [ 16 21 ]
    Cost Ctxts:
      main ctxt (stage 0)1.1, child ctxts:[0], rows:1000000.000000 (group), cost: 540.666667
  4: CPhysicalStreamAgg( Global ) Grp Cols: ["x3" (2)], Minimal Grp Cols:["x3" (2)], Generates Duplicates :[ 0 ]  [ 0 6 ]
    Cost Ctxts:
      main ctxt (stage 0)1.1, child ctxts:[5], rows:1000000.000000 (group), cost: 733.570017
  5: CPhysicalHashAgg( Global ) Grp Cols: ["x3" (2)], Minimal Grp Cols:["x3" (2)], Generates Duplicates :[ 0 ]  (High) [ 0 6 ]
    Cost Ctxts:
      main ctxt (stage 0)1.1, child ctxts:[0], rows:1000000.000000 (group), cost: 493.801333
  6: CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "s" (10), nulls colocated ], opfamilies: (1977,1.0), [ 7 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1000000.000000 (group), cost: 502.148000
  7: CPhysicalMotionRandom [ 7 ]
    Cost Ctxts:
      main ctxt (stage 0)2.0, child ctxts:[1], rows:1000000.000000 (group), cost: 502.148000
  8: CPhysicalSort  ( (412,1.0), "s" (10), NULLsLast )  [ 7 ]
    Cost Ctxts:
      main ctxt (stage 0)5.0, child ctxts:[0], rows:1000000.000000 (group), cost: 779.548684
      main ctxt (stage 0)3.0, child ctxts:[2], rows:1000000.000000 (group), cost: 779.548684
      main ctxt (stage 0)4.0, child ctxts:[1], rows:1000000.000000 (group), cost: 771.202017
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [HASHED: [ CScalarIdent "s" (10), nulls colocated ], opfamilies: (1977,1.0), match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:6
    1 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [ANY  EOperatorId: 131  match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:5
    2 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [RANDOM match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:7
    3 (stage 0): (req CTEs: [], req order: [( (412,1.0), "s" (10), NULLsLast )  match: satisfy ], req dist: [RANDOM match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:8
    4 (stage 0): (req CTEs: [], req order: [( (412,1.0), "s" (10), NULLsLast )  match: satisfy ], req dist: [ANY  EOperatorId: 136  match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:8
    5 (stage 0): (req CTEs: [], req order: [( (412,1.0), "s" (10), NULLsLast )  match: satisfy ], req dist: [HASHED: [ CScalarIdent "s" (10), nulls colocated ], opfamilies: (1977,1.0), match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:8

Group 6 ():
  0: CScalarProjectList [ 5 ]

Group 5 ():
  0: CScalarProjectElement "s" (10) [ 4 ]

Group 4 ():
  0: CScalarAggFunc (sum , Distinct: false , Aggregate Stage: Global) [ 2 3 3 3 ]

Group 3 ():
  0: CScalarValuesList [ ]

Group 2 ():
  0: CScalarValuesList [ 1 ]

Group 1 ():
  0: CScalarIdent "x1" (0) [ ]

Group 0 (#GExprs: 5):
  0: CLogicalGet "bar1" ("bar1"), Columns: ["x1" (0), "x2" (1), "x3" (2), "ctid" (3), "xmin" (4), "cmin" (5), "xmax" (6), "cmax" (7), "tableoid" (8), "gp_segment_id" (9)] Key sets: {[3,9]} [ ]
  1: CPhysicalTableScan "bar1" ("bar1") [ ]
    Cost Ctxts:
      main ctxt (stage 0)1.0, child ctxts:[], rows:1000000.000000 (group), cost: 438.700000
  2: CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "x3" (2), nulls colocated ], opfamilies: (1977,1.0), [ 0 ]
    Cost Ctxts:
      main ctxt (stage 0)0.0, child ctxts:[1], rows:1000000.000000 (group), cost: 452.006667
  3: CPhysicalMotionRandom [ 0 ]
    Cost Ctxts:
      main ctxt (stage 0)2.0, child ctxts:[1], rows:1000000.000000 (group), cost: 452.006667
  4: CPhysicalSort  ( (97,1.0), "x3" (2), NULLsLast )  [ 0 ]
    Cost Ctxts:
      main ctxt (stage 0)5.0, child ctxts:[0], rows:1000000.000000 (group), cost: 729.407350
      main ctxt (stage 0)3.0, child ctxts:[2], rows:1000000.000000 (group), cost: 729.407350
      main ctxt (stage 0)4.0, child ctxts:[1], rows:1000000.000000 (group), cost: 721.060684
  Grp OptCtxts:
    0 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [HASHED: [ CScalarIdent "x3" (2), nulls colocated ], opfamilies: (1977,1.0), match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:2
    1 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [ANY  EOperatorId: 131  match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:1
    2 (stage 0): (req CTEs: [], req order: [<empty> match: satisfy ], req dist: [RANDOM match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:3
    3 (stage 0): (req CTEs: [], req order: [( (97,1.0), "x3" (2), NULLsLast )  match: satisfy ], req dist: [RANDOM match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:4
    4 (stage 0): (req CTEs: [], req order: [( (97,1.0), "x3" (2), NULLsLast )  match: satisfy ], req dist: [ANY  EOperatorId: 136  match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:4
    5 (stage 0): (req CTEs: [], req order: [( (97,1.0), "x3" (2), NULLsLast )  match: satisfy ], req dist: [HASHED: [ CScalarIdent "x3" (2), nulls colocated ], opfamilies: (1977,1.0), match: satisfy], req rewind: [], req rewind: [NONE NO-MOTION match: satisfy], req partition propagation: [<empty> match: satisfy ]) => Best Expr:4
```
ORCA Physical Plan:
```
+--CPhysicalLimit <empty> global   rows:1   width:8  rebinds:1   cost:534.898930   origin: [Grp:12, GrpExpr:2]
   |--CPhysicalMotionGather(master)   rows:1   width:8  rebinds:1   cost:534.898922   origin: [Grp:23, GrpExpr:2]
   |  +--CPhysicalLimit <empty> local   rows:1   width:8  rebinds:1   cost:534.898892   origin: [Grp:23, GrpExpr:1]
   |     |--CPhysicalHashAgg( Global, multi-stage ) Grp Cols: ["s" (10)], Minimal Grp Cols:["s" (10)], Generates Duplicates :[ 1 ]    rows:1000   width:8  rebinds:1   cost:534.898889   origin: [Grp:9, GrpExpr:3]
   |     |  |--CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "s" (10), nulls colocated ], opfamilies: (1977,1.0),   rows:1000   width:8  rebinds:1   cost:534.857095   origin: [Grp:22, GrpExpr:3]
   |     |  |  +--CPhysicalHashAgg( Local, multi-stage ) Grp Cols: ["s" (10)], Minimal Grp Cols:["s" (10)], Generates Duplicates :[ 1 ]    rows:1000   width:8  rebinds:1   cost:534.848748   origin: [Grp:22, GrpExpr:2]
   |     |  |     |--CPhysicalHashAgg( Global ) Grp Cols: ["x3" (2)], Minimal Grp Cols:["x3" (2)], Generates Duplicates :[ 0 ]    rows:1000000   width:12  rebinds:1   cost:493.801333   origin: [Grp:7, GrpExpr:5]
   |     |  |     |  |--CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "x3" (2), nulls colocated ], opfamilies: (1977,1.0),   rows:1000000   width:38  rebinds:1   cost:452.006667   origin: [Grp:0, GrpExpr:2]
   |     |  |     |  |  +--CPhysicalTableScan "bar1" ("bar1")   rows:1000000   width:38  rebinds:1   cost:438.700000   origin: [Grp:0, GrpExpr:1]
   |     |  |     |  +--CScalarProjectList   origin: [Grp:6, GrpExpr:0]
   |     |  |     |     +--CScalarProjectElement "s" (10)   origin: [Grp:5, GrpExpr:0]
   |     |  |     |        +--CScalarAggFunc (sum , Distinct: false , Aggregate Stage: Global)   origin: [Grp:4, GrpExpr:0]
   |     |  |     |           |--CScalarValuesList   origin: [Grp:2, GrpExpr:0]
   |     |  |     |           |  +--CScalarIdent "x1" (0)   origin: [Grp:1, GrpExpr:0]
   |     |  |     |           |--CScalarValuesList   origin: [Grp:3, GrpExpr:0]
   |     |  |     |           |--CScalarValuesList   origin: [Grp:3, GrpExpr:0]
   |     |  |     |           +--CScalarValuesList   origin: [Grp:3, GrpExpr:0]
   |     |  |     +--CScalarProjectList   origin: [Grp:8, GrpExpr:0]
   |     |  +--CScalarProjectList   origin: [Grp:8, GrpExpr:0]
   |     |--CScalarConst (0)   origin: [Grp:10, GrpExpr:0]
   |     +--CScalarConst (1)   origin: [Grp:11, GrpExpr:0]
   |--CScalarConst (0)   origin: [Grp:10, GrpExpr:0]
   +--CScalarConst (1)   origin: [Grp:11, GrpExpr:0]
"
```

By comparing the Postgres plan and ORCA plan, I understood that In the above plan, we should be having one more Limit before the "CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "s" (10), nulls colocated ], opfamilies: (1977,1.0),   rows:1000   width:8  rebinds:1   cost:534.857095   origin: [Grp:22, GrpExpr:3]". In order to have the LIMIT there, Group-22 of the memo structure should have CPhysicalLimit as one of the group expressions. All the expressions in Group-22 are transformations of CLogicalGbAgg. So if we add a transformation(xform) rule from CLogicalGbAgg to Limit, we can get the Limit expression generated in Group-22. Once it is generated rest of the framework in place will take care of generating plan with a limit as it results in less cost as compared to the current plan.

## Miscellaneous Learnings in Process
* Debugging query flow from MDP files.
* Learned about a few of guc options and their usage.
* Setup and started using aliases(present in https://github.com/pivotal/gp-qpa-ci-infrastructure/tree/master/scripts) for building and installing Greenplum

## Questions
1. Why did we integrate Optimizer code into Greenplum code. By doing so, aren't we limiting the modularity of ORCA?
2. Does ORCA cache and reuse the plan if the same query is submitted?


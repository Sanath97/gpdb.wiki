This page includes details on progress made so far in implementing the split-update feature. It also includes new changes that are still required to be made. 

## Feature:
Currently, every update query in ORCA is using split-update, which performs and update as a combination of `delete` and `insert`. Updating this way is slower than the `real` update provided by postgres. This story requires to eliminate usage of split-update if the updating columns in the query are not distributed columns. 

`UPDATE foo SET b = 4;`

**Current Plan**:
```
Update on public.foo
   ->  Result
         Output: foo_1.a, foo_1.b, (DMLAction), foo_1.ctid, foo_1.gp_segment_id
         ->  Split
               Output: foo_1.a, foo_1.b, foo_1.ctid, foo_1.gp_segment_id, DMLAction
               ->  Seq Scan on public.foo foo_1
                     Output: foo_1.a, foo_1.b, 4, foo_1.ctid, foo_1.gp_segment_id
 Optimizer: Pivotal Optimizer (GPORCA)
```

**Desired Plan**:
```
Update on public.foo
   ->  Seq Scan on public.foo
         Output: a, 4, ctid, gp_segment_id
 Optimizer: Postgres query optimizer
```

## Progress so far:
Primary intuition was to remove the `Split` node and all its children information that was added to every `update` query as part of the `CXformUpdate2DML`. 

Transformed expression for above query, before updating:
```
+--CLogicalDML (Update, "foo"), Affected Columns: ["a" (0), "b" (1)], Action: ("ColRef_0010" (10)), Oid: ("ColRef_0011" (11)), "ctid" (2), "gp_segment_id" (8)
   +--CLogicalProject
      |--CLogicalSplit -- Delete Columns: ["a" (0), "b" (1)], Insert Columns: ["a" (0), "b" (9)], "ctid" (2), "gp_segment_id" (8), "ColRef_0010" (10)
      |  |--CLogicalProject   origin: [Grp:4, GrpExpr:0]
      |  +--CScalarProjectList
      |     +--CScalarProjectElement "ColRef_0010" (10)
      |        +--CScalarDMLAction
      +--CScalarProjectList
         +--CScalarProjectElement "ColRef_0011" (11)
            +--CScalarConst (32768)
```
After updating:
```
+--CLogicalDML (Update, "foo"), Affected Columns: ["a" (0), "b" (1)], Action: ("ColRef_0010" (10)), Oid: ("ColRef_0011" (11)), "ctid" (2), "gp_segment_id" (8)
   +--CLogicalProject
      |--CLogicalGet "foo" ("foo"), Columns: ["a" (0), "b" (1), "ctid" (2), "xmin" (3), "cmin" (4), "xmax" (5), "cmax" (6), "tableoid" (7), "gp_segment_id" (8)] Key sets: {[2,8]}   origin: [Grp:0, GrpExpr:0]
      +--CScalarProjectList   origin: [Grp:3, GrpExpr:0]
         +--CScalarProjectElement "b" (9)   origin: [Grp:2, GrpExpr:0]
```

But when we did that, we were not able to generate physical plan and faced error: `No plan has been computed for required properties`. After some investigation, I found that this was thrown because `Action` column used in the `LogicalDML` of above tree is not projected by any of its children in the second expression(after we modified). This `Action` column was a required local column of the `CPhysicalDML` operator which was later created from `CLogicalDML` by `CXformImplementDML` Xform. As this required column was missing error was thrown.

I've resolved it by making `Action` column not required. `Action` column is not required in our case as we are not using `split-update`. When I made that change I was able to generate below physical plan 

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "b" (9)], Action: ("ColRef_0010" (10)), Oid: ("ColRef_0011" (11)), "ctid" (2), "gp_segment_id" (8)   rows:100000   width:1  rebinds:1   cost:2776.914667   origin: [Grp:5, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:100000   width:1  rebinds:1   cost:433.164667   origin: [Grp:4, GrpExpr:1]
      |--CPhysicalTableScan "foo" ("foo")   rows:100000   width:38  rebinds:1   cost:431.696667   origin: [Grp:0, GrpExpr:1]
      +--CScalarProjectList   origin: [Grp:3, GrpExpr:0]
         +--CScalarProjectElement "b" (9)   origin: [Grp:2, GrpExpr:0]
            +--CScalarConst (3)   origin: [Grp:1, GrpExpr:0]
```

After this, I've faced below issue `DETAIL:  DXL-to-PlStmt Translation: Attribute number 10 not found in project list`. This was again because   the `Action` column which was Attribute 10 is not projected in expression and `CTranslatorDXLToPlStmt::TranslateDXLDml` was expecting the Action column for `update`. I've also modified that part of the code to not expect `Action` column for `UPDATE` operator and was able to generate planned statement and also plan in the expected way.

## Various update queries:
1. General update on a table on non-distributed key -  `update foo set b=2;`
2. Conditional update on a table on non-distributed key - `update foo set b=3 where a=2;`
3. Update non-distributed key with a join - `update foo as f set b=b.d from bar as b where f.a=b.c;`
4. Update non-distributed key on a table with a subquery - `update foo set b=subquery.c from (select c from bar) as subquery`
5. Update with a WITH clause - `with cte as (select c from bar) update foo set b=cte.c from cte;`

With the above changes, I've tested all the above update queries and all of them are generating expected plans and are working.

Changes can be seen here: https://github.com/greenplum-db/gpdb/compare/master...Sanath97:split_update2?expand=1

## Remaining work and plan forward:
With current changes `UPADATE`s on distributed columns will not work and throw the same error: "Attribute 10 missing" because that part was commented as part of earlier changes but is required as this expression uses a split-update. For Updates on non-distributed columns above changes work but not on distributed columns as we changed `if` conditions to work on non-distributed columns. This is when a new operator comes into the picture. We call it as `CLogicalInPlaceUpdate`. Moving forward let us call `CLogicalUpdate` as `CLogicalSplitUpdate` for clarity. Below is the flow to implementing the feature with the new approach.

1. In the pre-processing stage itself, if the root operator of the expression tree is a `CLogicalSplitUpdate` and all the updating columns are non-distributed columns, then we need not require a split operator and can directly convert that `CLogicalSplitUpdate` to a `CLogicalInPlaceUpdate` in the pre-processing stage itself.

2. The new `CLogicalInPlaceUpdate` has an xform `CxFormInplaceUpdate2DML` which as the name suggests, converts `CLogicalInPlaceUpdate` operator to `CLogicalDML`.

3. We add a new operator to the enum `CLogicalDML::EDMLOperator` to include `EdmlInPlaceUpdate` and use this as the operator while creating a `CLogicalDML` object from the above xform.

4. In the further steps of optimization: Specifying required local column properties for `CPhysicalDML` operator AND translating DXL to Plan statement, we make use of the above-created operator and include/exclude columns required for the new Inplace-Update without touching the existing Split-Update. This way we can leverage both updates on distributed and non-distributed columns without touching one another.

5. Adding new unit and regression tests for Inplace-Update. 

6. Modify a few existing tests output plans as they might not use Split-Update after this change.
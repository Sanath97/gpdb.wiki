This page includes details on progress made so far in implementing the split-update feature. It also includes new changes that are still required to be made. 

## Feature:
Currently, every update query in ORCA is using split-update, which performs and update as a combination of `delete` and `insert`. Updating this way is slower than the `real` update provided by postgres. This story requires to eliminate usage of split-update if the updating columns in the query are not distributed columns. 


Consider below table
```
                                    Table "public.foo"
 Column |  Type   | Collation | Nullable | Default | Storage | Stats target | Description 
--------+---------+-----------+----------+---------+---------+--------------+-------------
 a      | integer |           |          |         | plain   |              | 
 b      | integer |           |          |         | plain   |              | 
Distributed by: (a)
Access method: heap
```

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

## Difference between Inplace-Update and Split-Update
Updates can be done using two mechanisms, Inplace and Split. Split-Update inorder to update a tuple, initially deletes the existing tuple and inserts the new modified tuple. Whereas, Inplace update does the update operation in-place without deleting and inserting a new version of row. Let us consider an example `Employees` table consisting of two columns: Location, Salary, and table is distributed by the `Location` column. Lets say we increased salary of all the employees by 5% and want to update the table with new salaries. Split-update inserts all new rows with updated salaries and deletes the old rows from the table. It then, re-distributes whole table inorder to satisfy the distribution property of the table. In this case even though we only updated salary(non-distributed) column split-update redistributes whole table which ends up placing the rows in the segments they were before distribution. This operation is not required for updates on non-distributed columns and consumes more time as compared to Inplace update operation. Moreover, Inplace update doesn't perform delete and insert to accomplish update operation which also makes it more efficient and faster.

## Progress so far:
Primary intuition was to remove the `Split` node and all its children information that was added to every `update` query by the `CXformUpdate2DML` xform. 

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

We have removed `TableOid` and `Action` with our changes as new `Update` only requires `ctid`, `gp_segment_id` and all the source columns of the updating table, rest of columns are not necessary for the update. But when we did that, we were not able to generate physical plan and faced error: `No plan has been computed for required properties`. After some investigation, I found that this was thrown because `Action` column used in the `LogicalDML` of above tree is not projected by any of its children in the second expression(after we modified). This `Action` column was a required local column of the `CPhysicalDML` operator which was later created from `CLogicalDML` by `CXformImplementDML` Xform. As this required column was missing error was thrown.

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

<details><summary>Old Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "b" (1)], Action: ("ColRef_0010" (10)), Oid: ("ColRef_0011" (11)), "ctid" (2), "gp_segment_id" (8)   rows:100000   width:1  rebinds:1   cost:7207.579333   origin: [Grp:5, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:200000   width:1  rebinds:1   cost:436.746000   origin: [Grp:13, GrpExpr:1]
      |--CPhysicalSplit -- Delete Columns: ["a" (0), "b" (1)], Insert Columns: ["a" (0), "b" (9)], "ctid" (2), "gp_segment_id" (8), Action: "ColRef_0010" (10)   rows:200000   width:1  rebinds:1   cost:435.012667   origin: [Grp:9, GrpExpr:1]
      |  |--CPhysicalComputeScalar   rows:100000   width:1  rebinds:1   cost:433.546000   origin: [Grp:4, GrpExpr:1]
      |  |  |--CPhysicalTableScan "foo" ("foo")   rows:100000   width:38  rebinds:1   cost:431.696667   origin: [Grp:0, GrpExpr:1]
      |  |  +--CScalarProjectList   origin: [Grp:3, GrpExpr:0]
      |  |     +--CScalarProjectElement "b" (9)   origin: [Grp:2, GrpExpr:0]
      |  |        +--CScalarConst (2)   origin: [Grp:1, GrpExpr:0]
      |  +--CScalarProjectList   origin: [Grp:8, GrpExpr:0]
      |     +--CScalarProjectElement "ColRef_0010" (10)   origin: [Grp:7, GrpExpr:0]
      |        +--CScalarDMLAction   origin: [Grp:6, GrpExpr:0]
      +--CScalarProjectList   origin: [Grp:12, GrpExpr:0]
         +--CScalarProjectElement "ColRef_0011" (11)   origin: [Grp:11, GrpExpr:0]
            +--CScalarConst (32768)   origin: [Grp:10, GrpExpr:0]
```

</p>
</details>

<details><summary>New Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "b" (9)], Action: ("ColRef_0010" (10)), Oid: ("ColRef_0011" (11)), "ctid" (2), "gp_segment_id" (8)   rows:10   width:1  rebinds:1   cost:431.234591   origin: [Grp:5, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:10   width:1  rebinds:1   cost:431.000216   origin: [Grp:4, GrpExpr:1]
      |--CPhysicalTableScan "foo" ("foo")   rows:10   width:38  rebinds:1   cost:431.000070   origin: [Grp:0, GrpExpr:1]
      +--CScalarProjectList   origin: [Grp:3, GrpExpr:0]
         +--CScalarProjectElement "b" (9)   origin: [Grp:2, GrpExpr:0]
            +--CScalarConst (2)   origin: [Grp:1, GrpExpr:0]
```

</p>
</details>

2. Conditional update on a table on non-distributed key - `update foo set b=3 where a=2;`
<details><summary>Old Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "b" (1)], Action: ("ColRef_0010" (10)), Oid: ("ColRef_0011" (11)), "ctid" (2), "gp_segment_id" (8)   rows:1   width:1  rebinds:1   cost:432.861092   origin: [Grp:9, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:2   width:1  rebinds:1   cost:432.793384   origin: [Grp:17, GrpExpr:1]
      |--CPhysicalSplit -- Delete Columns: ["a" (0), "b" (1)], Insert Columns: ["a" (0), "b" (9)], "ctid" (2), "gp_segment_id" (8), Action: "ColRef_0010" (10)   rows:2   width:1  rebinds:1   cost:432.793366   origin: [Grp:13, GrpExpr:1]
      |  |--CPhysicalComputeScalar   rows:1   width:1  rebinds:1   cost:432.793352   origin: [Grp:8, GrpExpr:1]
      |  |  |--CPhysicalFilter   rows:1   width:38  rebinds:1   cost:432.793344   origin: [Grp:4, GrpExpr:1]
      |  |  |  |--CPhysicalTableScan "foo" ("foo")   rows:100000   width:38  rebinds:1   cost:431.696667   origin: [Grp:0, GrpExpr:1]
      |  |  |  +--CScalarCmp (=)   origin: [Grp:3, GrpExpr:0]
      |  |  |     |--CScalarIdent "a" (0)   origin: [Grp:1, GrpExpr:0]
      |  |  |     +--CScalarConst (2)   origin: [Grp:2, GrpExpr:0]
      |  |  +--CScalarProjectList   origin: [Grp:7, GrpExpr:0]
      |  |     +--CScalarProjectElement "b" (9)   origin: [Grp:6, GrpExpr:0]
      |  |        +--CScalarConst (3)   origin: [Grp:5, GrpExpr:0]
      |  +--CScalarProjectList   origin: [Grp:12, GrpExpr:0]
      |     +--CScalarProjectElement "ColRef_0010" (10)   origin: [Grp:11, GrpExpr:0]
      |        +--CScalarDMLAction   origin: [Grp:10, GrpExpr:0]
      +--CScalarProjectList   origin: [Grp:16, GrpExpr:0]
         +--CScalarProjectElement "ColRef_0011" (11)   origin: [Grp:15, GrpExpr:0]
            +--CScalarConst (32768)   origin: [Grp:14, GrpExpr:0]```
```

</p>
</details>

<details><summary>New Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "b" (9)], Action: ("ColRef_0010" (10)), Oid: ("ColRef_0011" (11)), "ctid" (2), "gp_segment_id" (8)   rows:1   width:1  rebinds:1   cost:431.023990   origin: [Grp:9, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:1   width:1  rebinds:1   cost:431.000553   origin: [Grp:8, GrpExpr:1]
      |--CPhysicalFilter   rows:1   width:38  rebinds:1   cost:431.000547   origin: [Grp:4, GrpExpr:1]
      |  |--CPhysicalTableScan "foo" ("foo")   rows:10   width:38  rebinds:1   cost:431.000209   origin: [Grp:0, GrpExpr:1]
      |  +--CScalarCmp (=)   origin: [Grp:3, GrpExpr:0]
      |     |--CScalarIdent "a" (0)   origin: [Grp:1, GrpExpr:0]
      |     +--CScalarConst (2)   origin: [Grp:2, GrpExpr:0]
      +--CScalarProjectList   origin: [Grp:7, GrpExpr:0]
         +--CScalarProjectElement "b" (9)   origin: [Grp:6, GrpExpr:0]
            +--CScalarConst (3)   origin: [Grp:5, GrpExpr:0]
```

</p>
</details>


3. Update non-distributed key with a join - `update foo as f set b=b.d from bar as b where f.a=b.c;`
<details><summary>Old Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "b" (1)], Action: ("ColRef_0018" (18)), Oid: ("ColRef_0019" (19)), "ctid" (2), "gp_segment_id" (8)   rows:1   width:76  rebinds:1   cost:870.039483   origin: [Grp:6, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:2   width:1  rebinds:1   cost:869.971775   origin: [Grp:14, GrpExpr:1]
      |--CPhysicalSplit -- Delete Columns: ["a" (0), "b" (1)], Insert Columns: ["a" (0), "d" (10)], "ctid" (2), "gp_segment_id" (8), Action: "ColRef_0018" (18)   rows:2   width:76  rebinds:1   cost:869.971758   origin: [Grp:10, GrpExpr:1]
      |  |--CPhysicalInnerHashJoin   rows:1   width:76  rebinds:1   cost:869.971743   origin: [Grp:5, GrpExpr:4]
      |  |  |--CPhysicalTableScan "foo" ("foo")   rows:100000   width:38  rebinds:1   cost:431.696667   origin: [Grp:0, GrpExpr:1]
      |  |  |--CPhysicalTableScan "bar" ("bar")   rows:1   width:38  rebinds:1   cost:431.000021   origin: [Grp:1, GrpExpr:1]
      |  |  +--CScalarCmp (=)   origin: [Grp:4, GrpExpr:0]
      |  |     |--CScalarIdent "a" (0)   origin: [Grp:2, GrpExpr:0]
      |  |     +--CScalarIdent "c" (9)   origin: [Grp:3, GrpExpr:0]
      |  +--CScalarProjectList   origin: [Grp:9, GrpExpr:0]
      |     +--CScalarProjectElement "ColRef_0018" (18)   origin: [Grp:8, GrpExpr:0]
      |        +--CScalarDMLAction   origin: [Grp:7, GrpExpr:0]
      +--CScalarProjectList   origin: [Grp:13, GrpExpr:0]
         +--CScalarProjectElement "ColRef_0019" (19)   origin: [Grp:12, GrpExpr:0]
            +--CScalarConst (32768)   origin: [Grp:11, GrpExpr:0]
```

</p>
</details>

<details><summary>New Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "d" (10)], Action: ("ColRef_0018" (18)), Oid: ("ColRef_0019" (19)), "ctid" (2), "gp_segment_id" (8)   rows:1   width:76  rebinds:1   cost:862.026069   origin: [Grp:6, GrpExpr:2]
   +--CPhysicalInnerHashJoin   rows:1   width:76  rebinds:1   cost:862.002631   origin: [Grp:5, GrpExpr:4]
      |--CPhysicalTableScan "foo" ("foo")   rows:10   width:38  rebinds:1   cost:431.000209   origin: [Grp:0, GrpExpr:1]
      |--CPhysicalTableScan "bar" ("bar")   rows:1   width:38  rebinds:1   cost:431.000021   origin: [Grp:1, GrpExpr:1]
      +--CScalarCmp (=)   origin: [Grp:4, GrpExpr:0]
         |--CScalarIdent "a" (0)   origin: [Grp:2, GrpExpr:0]
         +--CScalarIdent "c" (9)   origin: [Grp:3, GrpExpr:0]
```

</p>
</details>

4. Update non-distributed key on a table with a subquery - `update foo set b=subquery.c from (select c from bar) as subquery`

<details><summary>Old Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "b" (1)], Action: ("ColRef_0018" (18)), Oid: ("ColRef_0019" (19)), "ctid" (2), "gp_segment_id" (8)   rows:100000   width:72  rebinds:1   cost:1335993.772688   origin: [Grp:4, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:200000   width:1  rebinds:1   cost:1329222.939354   origin: [Grp:12, GrpExpr:1]
      |--CPhysicalSplit -- Delete Columns: ["a" (0), "b" (1)], Insert Columns: ["a" (0), "c" (9)], "ctid" (2), "gp_segment_id" (8), Action: "ColRef_0018" (18)   rows:200000   width:72  rebinds:1   cost:1329221.206021   origin: [Grp:8, GrpExpr:1]
      |  |--CPhysicalInnerNLJoin   rows:100000   width:72  rebinds:1   cost:1329219.739354   origin: [Grp:3, GrpExpr:4]
      |  |  |--CPhysicalTableScan "foo" ("foo")   rows:100000   width:38  rebinds:1   cost:431.696667   origin: [Grp:0, GrpExpr:1]
      |  |  |--CPhysicalSpool (Streaming)   rows:1   width:34  rebinds:1   cost:431.000085   origin: [Grp:1, GrpExpr:3]
      |  |  |  +--CPhysicalMotionBroadcast    rows:1   width:34  rebinds:1   cost:431.000081   origin: [Grp:1, GrpExpr:2]
      |  |  |     +--CPhysicalTableScan "bar" ("bar")   rows:1   width:34  rebinds:1   cost:431.000007   origin: [Grp:1, GrpExpr:1]
      |  |  +--CScalarConst (1)   origin: [Grp:2, GrpExpr:0]
      |  +--CScalarProjectList   origin: [Grp:7, GrpExpr:0]
      |     +--CScalarProjectElement "ColRef_0018" (18)   origin: [Grp:6, GrpExpr:0]
      |        +--CScalarDMLAction   origin: [Grp:5, GrpExpr:0]
      +--CScalarProjectList   origin: [Grp:11, GrpExpr:0]
         +--CScalarProjectElement "ColRef_0019" (19)   origin: [Grp:10, GrpExpr:0]
            +--CScalarConst (32768)   origin: [Grp:9, GrpExpr:0]
```

</p>
</details>

<details><summary>New Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "c" (9)], Action: ("ColRef_0018" (18)), Oid: ("ColRef_0019" (19)), "ctid" (2), "gp_segment_id" (8)   rows:10   width:72  rebinds:1   cost:1324032.758731   origin: [Grp:4, GrpExpr:2]
   +--CPhysicalInnerNLJoin   rows:10   width:72  rebinds:1   cost:1324032.524356   origin: [Grp:3, GrpExpr:4]
      |--CPhysicalTableScan "foo" ("foo")   rows:10   width:38  rebinds:1   cost:431.000070   origin: [Grp:0, GrpExpr:1]
      |--CPhysicalSpool (Streaming)   rows:1   width:34  rebinds:1   cost:431.000085   origin: [Grp:1, GrpExpr:3]
      |  +--CPhysicalMotionBroadcast    rows:1   width:34  rebinds:1   cost:431.000081   origin: [Grp:1, GrpExpr:2]
      |     +--CPhysicalTableScan "bar" ("bar")   rows:1   width:34  rebinds:1   cost:431.000007   origin: [Grp:1, GrpExpr:1]
      +--CScalarConst (1)   origin: [Grp:2, GrpExpr:0]
```

</p>
</details>


5. Update with a WITH clause - `with cte as (select c from bar) update foo set b=cte.c from cte;`
<details><summary>Old Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (9), "b" (10)], Action: ("ColRef_0027" (27)), Oid: ("ColRef_0028" (28)), "ctid" (11), "gp_segment_id" (17)   rows:100000   width:76  rebinds:1   cost:1335993.772688   origin: [Grp:5, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:200000   width:1  rebinds:1   cost:1329222.939354   origin: [Grp:13, GrpExpr:1]
      |--CPhysicalSplit -- Delete Columns: ["a" (9), "b" (10)], Insert Columns: ["a" (9), "c" (18)], "ctid" (11), "gp_segment_id" (17), Action: "ColRef_0027" (27)   rows:200000   width:76  rebinds:1   cost:1329221.206021   origin: [Grp:9, GrpExpr:1]
      |  |--CPhysicalFilter   rows:100000   width:76  rebinds:1   cost:1329219.739354   origin: [Grp:4, GrpExpr:2]
      |  |  |--CPhysicalInnerNLJoin   rows:100000   width:76  rebinds:1   cost:1329219.739354   origin: [Grp:3, GrpExpr:4]
      |  |  |  |--CPhysicalTableScan "foo" ("foo")   rows:100000   width:38  rebinds:1   cost:431.696667   origin: [Grp:0, GrpExpr:1]
      |  |  |  |--CPhysicalSpool (Streaming)   rows:1   width:38  rebinds:1   cost:431.000085   origin: [Grp:1, GrpExpr:5]
      |  |  |  |  +--CPhysicalMotionBroadcast    rows:1   width:38  rebinds:1   cost:431.000081   origin: [Grp:1, GrpExpr:4]
      |  |  |  |     +--CPhysicalTableScan "bar" ("bar")   rows:1   width:38  rebinds:1   cost:431.000007   origin: [Grp:1, GrpExpr:2]
      |  |  |  +--CScalarConst (1)   origin: [Grp:2, GrpExpr:0]
      |  |  +--CScalarConst (1)   origin: [Grp:2, GrpExpr:0]
      |  +--CScalarProjectList   origin: [Grp:8, GrpExpr:0]
      |     +--CScalarProjectElement "ColRef_0027" (27)   origin: [Grp:7, GrpExpr:0]
      |        +--CScalarDMLAction   origin: [Grp:6, GrpExpr:0]
      +--CScalarProjectList   origin: [Grp:12, GrpExpr:0]
         +--CScalarProjectElement "ColRef_0028" (28)   origin: [Grp:11, GrpExpr:0]
            +--CScalarConst (32768)   origin: [Grp:10, GrpExpr:0]
```

</p>
</details>


<details><summary>New Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (9), "c" (18)], Action: ("ColRef_0027" (27)), Oid: ("ColRef_0028" (28)), "ctid" (11), "gp_segment_id" (17)   rows:10   width:76  rebinds:1   cost:1324032.758731   origin: [Grp:5, GrpExpr:2]
   +--CPhysicalFilter   rows:10   width:76  rebinds:1   cost:1324032.524356   origin: [Grp:4, GrpExpr:2]
      |--CPhysicalInnerNLJoin   rows:10   width:76  rebinds:1   cost:1324032.524356   origin: [Grp:3, GrpExpr:4]
      |  |--CPhysicalTableScan "foo" ("foo")   rows:10   width:38  rebinds:1   cost:431.000070   origin: [Grp:0, GrpExpr:1]
      |  |--CPhysicalSpool (Streaming)   rows:1   width:38  rebinds:1   cost:431.000085   origin: [Grp:1, GrpExpr:5]
      |  |  +--CPhysicalMotionBroadcast    rows:1   width:38  rebinds:1   cost:431.000081   origin: [Grp:1, GrpExpr:4]
      |  |     +--CPhysicalTableScan "bar" ("bar")   rows:1   width:38  rebinds:1   cost:431.000007   origin: [Grp:1, GrpExpr:2]
      |  +--CScalarConst (1)   origin: [Grp:2, GrpExpr:0]
      +--CScalarConst (1)   origin: [Grp:2, GrpExpr:0]
```

</p>
</details>

6. Update both distributed and non-distributed key in a table - `update foo set b=4,a=3 where a=2;`

<details><summary>Old Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "b" (1)], Action: ("ColRef_0011" (11)), Oid: ("ColRef_0012" (12)), "ctid" (2), "gp_segment_id" (8)   rows:1   width:1  rebinds:1   cost:432.861139   origin: [Grp:11, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:2   width:1  rebinds:1   cost:432.793431   origin: [Grp:19, GrpExpr:1]
      |--CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "a" (0), nulls colocated, duplicate sensitive ], opfamilies: (1977,1.0),   rows:2   width:1  rebinds:1   cost:432.793414   origin: [Grp:15, GrpExpr:2]
      |  +--CPhysicalSplit -- Delete Columns: ["a" (0), "b" (1)], Insert Columns: ["a" (9), "b" (10)], "ctid" (2), "gp_segment_id" (8), Action: "ColRef_0011" (11)   rows:2   width:1  rebinds:1   cost:432.793368   origin: [Grp:15, GrpExpr:1]
      |     |--CPhysicalComputeScalar   rows:1   width:1  rebinds:1   cost:432.793353   origin: [Grp:10, GrpExpr:1]
      |     |  |--CPhysicalFilter   rows:1   width:38  rebinds:1   cost:432.793344   origin: [Grp:4, GrpExpr:1]
      |     |  |  |--CPhysicalTableScan "foo" ("foo")   rows:100000   width:38  rebinds:1   cost:431.696667   origin: [Grp:0, GrpExpr:1]
      |     |  |  +--CScalarCmp (=)   origin: [Grp:3, GrpExpr:0]
      |     |  |     |--CScalarIdent "a" (0)   origin: [Grp:1, GrpExpr:0]
      |     |  |     +--CScalarConst (2)   origin: [Grp:2, GrpExpr:0]
      |     |  +--CScalarProjectList   origin: [Grp:9, GrpExpr:0]
      |     |     |--CScalarProjectElement "a" (9)   origin: [Grp:6, GrpExpr:0]
      |     |     |  +--CScalarConst (3)   origin: [Grp:5, GrpExpr:0]
      |     |     +--CScalarProjectElement "b" (10)   origin: [Grp:8, GrpExpr:0]
      |     |        +--CScalarConst (4)   origin: [Grp:7, GrpExpr:0]
      |     +--CScalarProjectList   origin: [Grp:14, GrpExpr:0]
      |        +--CScalarProjectElement "ColRef_0011" (11)   origin: [Grp:13, GrpExpr:0]
      |           +--CScalarDMLAction   origin: [Grp:12, GrpExpr:0]
      +--CScalarProjectList   origin: [Grp:18, GrpExpr:0]
         +--CScalarProjectElement "ColRef_0012" (12)   origin: [Grp:17, GrpExpr:0]
            +--CScalarConst (32768)   origin: [Grp:16, GrpExpr:0]
```

</p>
</details>


<details><summary>New Plan</summary>
<p>

```
+--CPhysicalDML (Update, "foo"), Source Columns: ["a" (0), "b" (1)], Action: ("ColRef_0011" (11)), Oid: ("ColRef_0012" (12)), "ctid" (2), "gp_segment_id" (8)   rows:1   width:1  rebinds:1   cost:431.047494   origin: [Grp:11, GrpExpr:2]
   +--CPhysicalComputeScalar   rows:2   width:1  rebinds:1   cost:431.000619   origin: [Grp:19, GrpExpr:1]
      |--CPhysicalMotionHashDistribute HASHED: [ CScalarIdent "a" (0), nulls colocated, duplicate sensitive ], opfamilies: (1977,1.0),   rows:2   width:1  rebinds:1   cost:431.000607   origin: [Grp:15, GrpExpr:2]
      |  +--CPhysicalSplit -- Delete Columns: ["a" (0), "b" (1)], Insert Columns: ["a" (9), "b" (10)], "ctid" (2), "gp_segment_id" (8), Action: "ColRef_0011" (11)   rows:2   width:1  rebinds:1   cost:431.000570   origin: [Grp:15, GrpExpr:1]
      |     |--CPhysicalComputeScalar   rows:1   width:1  rebinds:1   cost:431.000558   origin: [Grp:10, GrpExpr:1]
      |     |  |--CPhysicalFilter   rows:1   width:38  rebinds:1   cost:431.000549   origin: [Grp:4, GrpExpr:1]
      |     |  |  |--CPhysicalTableScan "foo" ("foo")   rows:10   width:38  rebinds:1   cost:431.000209   origin: [Grp:0, GrpExpr:1]
      |     |  |  +--CScalarCmp (=)   origin: [Grp:3, GrpExpr:0]
      |     |  |     |--CScalarIdent "a" (0)   origin: [Grp:1, GrpExpr:0]
      |     |  |     +--CScalarConst (2)   origin: [Grp:2, GrpExpr:0]
      |     |  +--CScalarProjectList   origin: [Grp:9, GrpExpr:0]
      |     |     |--CScalarProjectElement "a" (9)   origin: [Grp:6, GrpExpr:0]
      |     |     |  +--CScalarConst (3)   origin: [Grp:5, GrpExpr:0]
      |     |     +--CScalarProjectElement "b" (10)   origin: [Grp:8, GrpExpr:0]
      |     |        +--CScalarConst (4)   origin: [Grp:7, GrpExpr:0]
      |     +--CScalarProjectList   origin: [Grp:14, GrpExpr:0]
      |        +--CScalarProjectElement "ColRef_0011" (11)   origin: [Grp:13, GrpExpr:0]
      |           +--CScalarDMLAction   origin: [Grp:12, GrpExpr:0]
      +--CScalarProjectList   origin: [Grp:18, GrpExpr:0]
         +--CScalarProjectElement "ColRef_0012" (12)   origin: [Grp:17, GrpExpr:0]
            +--CScalarConst (32768)   origin: [Grp:16, GrpExpr:0]
```

</p>
</details>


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
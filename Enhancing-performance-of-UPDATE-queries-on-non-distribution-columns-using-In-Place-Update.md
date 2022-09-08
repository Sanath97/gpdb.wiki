This page includes details on how we enhanced the performance of UPDATE queries on non-distribution columns by introducing a new In-Place Update operator instead of using the existing Split-Update.

## Background
Currently, all the UPDATE queries in ORCA are using a Split-Update mechanism internally to perform updates. Split-Update is basically performing an update operation as a combination of a Split and Update. Updating this way is slower than the real update provided by Postgres. This feature ensures to use In-Place update mechanism whenever updates are made on non-distribution and non-partition columns. Consider below table 

```
                                    Table "public.foo"
 Column |  Type   | Collation | Nullable | Default | Storage | Stats target | Description 
--------+---------+-----------+----------+---------+---------+--------------+-------------
   a    | integer |           |          |         | plain   |              | 
   b    | integer |           |          |         | plain   |              | 
Distributed by: (a)
Access method: heap
```

**Query**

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

## Difference between Split-Update and In-Place Update

<img width="590" alt="GP_Demo_System_2" src="https://user-images.githubusercontent.com/19362792/187253357-c89a5493-939d-40c1-917a-6a8c972d2f18.png">

Consider above Greenplum system with 2 segments and an **Employee**(**Location** varchar, **Salary** integer) table distributed by **Location**. 

**UseCase-1** 

From the above system, lets say employee with _EmpID_ 1 who is currently in _New York_ wants to move to _Boston_ and we want to make the update in the system, that is upading a distribution column. Greenplum uses a Split-Update mechanism here and the way it accomplishes this update is:

1. Scans table and finds rows that needs to be updated.
2. Splits those rows into two sets, one with old values(New York in our case) and other set with new values(Boston).
3. Re-distributes all these rows to ensure tuples land in appropriate segments to satisfy the distribution property(distributed by Location). That is tuples with city New York land in Segment-1 and Boston in Segment-2.
4. Updates the table: deletes tuples with old values(New York) and inserts tuples with new values(Boston).


**UseCase-2** 

Let's consider a case where all the employees irrespective of their location are given a 10% _Salary_ bonus by the company, that is updating a non-distribution column. Greenplum also uses a Split-Update mechanism here and performs the update similar to what it did in Usecase-1. There is one difference though, in this update Greenplum doesn't do a redistribution as it is not necessary because we are updating _Salary_, a non-distribution column. In Usecase-1 we used a Split-Update as we have to do a redistribution between them. There is no point in using two operations, Split and Update if we are not doing a redistribution. This is where an In-Place update comes into picture and we use the same for updating non-distribution columns. 

## Benefits of an In-Place Update
1. Avoids duplication of tuples and passing them up the tree twice (Split - Result, Result - Update).
2. Benefits from optimizations of real updates such as HOT chaining.
3. Query plans are much simpler and easier to understand.

## Key Implementation highlights:
Implementation of this feature required modifying various stages of query optimization. Below are the stages and key changes made in each stage.

**Preprocessing**
1. Added a Preprocessor function `ConvertSplitUpdateToInPlaceUpdate` in `CExpressionPreprocessor` to decide if the Update operator has to be proceeded with split update or in-place update based on the columns modified by the update operation.

2. Added a parameter `m_fSplit` in `CLogicalUpdate` operator to determine operator's type: Split/In-Place.
3. Added a parameter `m_fSplit` in `CLogicalDML` operator to determine operator's type: Split/In-Place.
4. Added a parameter `m_fSplit` in `CPhysicalDML` operator to determine operator's type: Split/In-Place.

**Exploration**

5. Modified XForm `CxFormUpdate2DML` to add or ignore _Split_ to the final alternate expression depending on `m_fSplit` value from the `CLogicalUpdate` operator.
6. Modified XForm `CxFormImplementDML` to pass along the `m_fSplit` value from the `CLogicalDML` to `CPhysicalDML` operator.

7. As we added a new parameter in `CPhysicalDML`, also added a parameter `m_fSplit` in `CDXLPhysicalDML` operator to correspond to the DXL node of PhysicalDML.
8. Modified `CParseHandlerPhysicalDML` to read and parse the newly added `m_fSplit` variable of CPhysicalDML operator.

**Translation**

9. Changed translator `CTranslatorExprToDXL` to include the split variable in the DXL representation of PhysicalDML operator.
10. Changed translator `CTranslatorDXLToPlStmt` so that value of `isSplitUpdates` in the Planned Statement is not always true but reflects the actual value of split variable carried down using various operators.
 
Along with above mentioned key changes, also changed minidump for a few existing queries and modified existing regression tests. To learn more about the code changes view this [Pull Request](https://github.com/greenplum-db/gpdb/pull/13889).  
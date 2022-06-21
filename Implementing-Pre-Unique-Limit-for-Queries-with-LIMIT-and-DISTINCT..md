This page includes details on what we did to implement the Pre-Unique Limit for queries with LIMIT and DISTINCT operators. I've added a new transformation rule as part of this story. This page also includes some basic details about XForms in general, types of XForms, and components of Xform: Patterns, Promise, Transform, and Xform added specifically for this feature.

## XForm
XForms are rules to transform an expression into another logically equivalent expression which might result in less execution time as compared to the original expression. They are applied to Logical operators.

## Fit in the Bigger Picture
XForms are applied in the Exploration and Implementation phases of the optimization process. After pre-processing the query and generating the initial Memo structure with all the operators, ORCA takes the root Group Expression and fetches XForms applicable for that operator. Fetched XForm's pattern is used to extract an expression with the operator of GE as the parent node and matches XForm's specified pattern from the Memo structure. Once a matching pattern is found in the Memo, transform is applied to that expression. Generated expression alternatives after transformation are inserted back into the Memo structure. Now the memo structure also has alternatives for the original expression which are used later in the optimization phase to pick the lowest-cost plan.

## Structure, Components, and Key Methods of XForm:
CXForm is the base class for all the XForms. It has CXFormExploration and CXFormImplementation as its child classes which are the base classes for all the XForms in the exploration and implementation stages respectively. Implementation XForms mostly convert Logical operators to actual physical operators.
### Key Components and Methods of XForm:
1. Pattern: This specifies the pattern, extracted expressions should match before being eligible to apply the transformation rule. The pattern check and expression extraction can be observed at (CGroupExpression.cpp::Transform, Line: #817)
2. Promise: Even after the specified pattern of xform is matched, we might not want to apply the xform. For instance, consider CXformSplitLimit, for which pattern is CLogicalLimit(CPatternLeaf, CPatternLeaf, CPatternLeaf). Any Limit operator matches this pattern but we don't want to split the limit into global and local unless the Limit is global OR the limit operator has Number of rows specified to it. These kinds of checks are made in the Promise function.
3. Transform: Implementation of the Actual transform function. It creates a transformed expression and the alternative results are added back to the memo structure.
4. FCompatible: This function is used to specify the compatibility of one XForm with another XForm. If two XForms are not compatible then even if the pattern matches the new XForm will not be applied. 
5. IsApplyOnce: If this function is overridden to return true, the XForm that overridden it will only be applied once, irrespective of alternatives being generated or not.

## Code Walk-through
https://github.com/greenplum-db/gpdb/pull/13685/files

## Issues Faced and Resolved:
### Issue - 1:
1. Infinite Binding of Expression because of SplitGbAgg and CXformAddLimitAfterSplitGbAgg: After applying new XForm(CXformAddLimitAfterSplitGbAgg), which is adding LocalLimit between Global and Local Logical Aggregates, Global Aggregate is being separated and split once again by SplitGbAgg XForm, and new XForm is applied to it and so on. This resulted in Infinite bindings. 

Original Expresion:
```
+--CLogicalLimit <empty> global   origin: [Grp:12, GrpExpr:1]
   |--CLogicalLimit <empty> local   origin: [Grp:23, GrpExpr:0]
   |  |--CLogicalGbAgg( Global ) Grp Cols: ["s" (10)][Global], Minimal Grp Cols: ["s" (10)], Generates Duplicates :[ 1 ]    origin: [Grp:9, GrpExpr:1]
   |  |  |--CLogicalGbAgg( Local ) Grp Cols: ["s" (10)][Local], Minimal Grp Cols: ["s" (10)], Generates Duplicates :[ 1 ]    origin: [Grp:22, GrpExpr:0]
   |  |  |  |--CLogicalGbAgg( Global ) Grp Cols: ["x3" (2)][Global], Minimal Grp Cols: [], Generates Duplicates :[ 0 ]    origin: [Grp:7, GrpExpr:0]
   |  |  |  +--CScalarProjectList   origin: [Grp:8, GrpExpr:0]
   |  |  +--CScalarProjectList   origin: [Grp:8, GrpExpr:0]
   |  |--CScalarConst (0)   origin: [Grp:10, GrpExpr:0]
   |  +--CScalarConst (1)   origin: [Grp:11, GrpExpr:0]
   |--CScalarConst (0)   origin: [Grp:10, GrpExpr:0]
   +--CScalarConst (1)   origin: [Grp:11, GrpExpr:0]
```

After Applying Transformation
```
+--CLogicalLimit <empty> global
   |--CLogicalLimit <empty> local
   |  |--CLogicalGbAgg( Global ) Grp Cols: ["s" (10)][Global], Minimal Grp Cols: ["s" (10)], Generates Duplicates :[ 1 ] 
   |  |  |--CLogicalLimit <empty> local
   |  |  |  |--CLogicalGbAgg( Local ) Grp Cols: ["s" (10)][Local], Minimal Grp Cols: ["s" (10)], Generates Duplicates :[ 1 ]    origin: [Grp:22, GrpExpr:0]
   |  |  |  |  |--CLogicalGbAgg( Global ) Grp Cols: ["x3" (2)][Global], Minimal Grp Cols: [], Generates Duplicates :[ 0 ]    origin: [Grp:7, GrpExpr:0]
   |  |  |  |  +--CScalarProjectList   origin: [Grp:8, GrpExpr:0]
   |  |  |  |--CScalarConst (0)   origin: [Grp:10, GrpExpr:0]
   |  |  |  +--CScalarConst (1)   origin: [Grp:11, GrpExpr:0]
   |  |  +--CScalarProjectList   origin: [Grp:8, GrpExpr:0]
   |  |--CScalarConst (0)   origin: [Grp:10, GrpExpr:0]
   |  +--CScalarConst (1)   origin: [Grp:11, GrpExpr:0]
   |--CScalarConst (0)   origin: [Grp:10, GrpExpr:0]
   +--CScalarConst (1)   origin: [Grp:11, GrpExpr:0]
```

### Resolution:
Since the issue is because of SplitGbAgg, I've made CXformAddLimitAfterSplitGbAgg incompatible with it. Because of this, for any group expression generated by CXformAddLimitAfterSplitGbAgg, SplitGbAgg is never applied as they are incompatible.

### Issue - 2:
Infinite bindings for inner LogicalGbAgg in one of the regression tests. Below is the query that's causing the issue.

<details><summary>Query</summary>
<p>

```sql
select avg(population) avg_p,CITY
from
(
with size0_cities(CITY,POPULATION) as (select city.name,city.population from city where city.population >= 350000)

select CITY,POPULATION from 
(
  with size1_cities(CITY,POPULATION) as ( select city,population from size0_cities where population >= 360000 )
  select CITY,POPULATION from 
  (
     with size2_cities(CITY,POPULATION) as (select city,population from size1_cities where population >= 370000)
     select CITY,POPULATION from
     (
       with size3_cities as (select city,population from  size2_cities where population >= 380000)
       select CITY,POPULATION from
       (
        with size4_cities as (select city,population from  size3_cities where population >= 390000)
        select CITY,POPULATION from
        (
         with size5_cities as (select city,population from  size4_cities where population >= 400000)
         select CITY,POPULATION from
         (
          with size6_cities as (select city,population from  size5_cities where population >= 410000)
          select CITY,POPULATION from
          (
           with size7_cities as (select city,population from  size6_cities where population >= 420000)
           select CITY,POPULATION from
           (
            with size8_cities as (select city,population from  size7_cities where population >= 430000)
            select CITY,POPULATION from
            (
             with size9_cities as (select city,population from  size8_cities where population >= 440000)
             select city,population from
             (
              with size10_cities as (select city,population from  size9_cities where population >= 6500000)
              select CITY,POPULATION from
              (
               with size11_cities as (select city,population from  size10_cities where population >= 7000000)
               select s1.city,s1.population from size11_cities s1,size1_cities s2
               UNION
               select s1.city,s1.population from size10_cities s1,size2_cities s2
               UNION
               select s1.city,s1.population from size9_cities s1,size3_cities s2
               UNION
               select s1.city,s1.population from size8_cities s1,size4_cities s2
               UNION
               select s1.city,s1.population from size7_cities s1,size5_cities s2
               UNION
               select s1.city,s1.population from size6_cities s1,size6_cities s2
              ) FOO11
             ) FOO10
            ) FOO9
           ) FOO8
          ) FOO7
         ) FOO6
        ) FOO5
       ) FOO4
     )FOO3
  ) FOO2
) FOO1 order by city
) FOO0 group by city order by avg_p,city
LIMIT 20;
```

</p>
</details>

Pattern causing the issue:
```
+--CLogicalLimit <empty> global
   |--CLogicalGbAgg
   |--|--CLogicalGbAgg
   |--|--|--CPatternTree
   |--|--+--CPatternLeaf
   |  +--CPatternLeaf
   |--CPatternLeaf
   +--CPatternLeaf
```

The plan for the query has a deep tree after the inner logical global Aggregate, due to the nested CTE's in the query. And the pattern for the new XForm also matches a `CPatternTree` even though we don't care about that part of the expression. Because of the deep tree, various different expressions are being generated within it, causing the same XForm to be applied multiple times and hence the infinite binding.

### Resolution:
Replaced `CPatternTree` in inner `CLogicalGbAgg` with `CPatternLeaf` as we don't care about the children of inner `CLogicalGbAgg`

## Issue of StreamingAggregate:
When we split LogicalGbAggregate into local and global, there is a possibility that local LogicalAggregate could be a Streaming HashAggregate, pushing down the limit to the top of Streaming HashAggregate might result in fewer rows than the requested number of rows as Streaming HashAgg generates duplicates. Streaming Aggregate is generated if there are a lot of DISTINCT values at the local hash aggregate level that the local in-memory Hash table isn't sufficient to store all of them. And, if the given limit rows count is really huge, then, there is a high possibility that the query picks some of the duplicates from the local level and redistributes them before applying the global aggregate. This could result in returning fewer rows than user-requested even though there might be the requested number of DISTINCT values for the given aggregate.

### Learnings from the Story:
1.   How does XForms work, and how to add one.
1.   Adding regression and unit tests.
1.   How to trigger, view and understand pipelines.
1.   A little bit about Aggregates.
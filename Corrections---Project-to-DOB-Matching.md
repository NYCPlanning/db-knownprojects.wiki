## Overview:
There are two kinds of reviews that we are asking you to do in this phase. The `review_dob` table contains every match we found between a DOB record and a non-DOB record (or a project containing multiple non-DOB records). These matches are based on where a DOB record's BBL geometry overlaps with the non-DOB record geometry, as long as the dates are close enough.

> Note: `Neighborhood Study Rezoning Commitments` and `Future Neighborhood Studies` are excluded from this process and will be added later

Sometimes, a DOB record will spatially overlap with only one thing. In this case, we can *assume* that this match is accurate and move forward with the unit adjustments. In these cases, we set `project_has_dob_multi` to 0. Because we're still developing our workflow, though, we don't want to make too many assumptions. That is why we are including these matches for you to verify.

In other cases, a DOB record will spatially overlap with **more than one** non-DOB record or verified project. In these cases, we cannot make any assumptions about how to automatically count up the units, since we don't know which match is the accurate one (remember that a DOB record cannot accurately match with more than one project). Because there is no automated way for us to move forward, we all projects with `project_has_dob_multi = 1` needs review. In these cases, we need you to do more than verify that the match we found is correct. We need you to tell us *which* of the matches is correct, and which are incorrect.

### The difference between `project_has_dob_multi` and `dob_multimatch`

If a DOB record matched with more than one project,

+ **`project_has_dob_multi`** will be 1 for *all records in that project*. This is to make it easy for you to identify projects with conflicts. For example, the following query will identify every project that matched with a DOB record, but that DOB record also matched with a different project. This would give you the context you need to tell us which match is the correct one.

```sql
SELECT * FROM review_dob
WHERE project_has_dob_multi = 1
```

+ **`dob_multimatch`** will be 1 for *just the DOB record in that project*. Because the DOB records are the only one's you are changing, this is so you can easily identify where we need you to make edits. The following query would give you every DOB match, where the DOB record matched with more than one project. You should be editing every record returned by this query.

It does not include the other records from the project, however, so refer to the previous query to get context information.

```sql
SELECT * FROM review_dob
WHERE dob_multimatch = 1
```


## Corrections table format and instructions

You will resolve all cases where `dob_multimatch = 1` through the `corrections_dob` table. In this table, you can either add or remove matches between a DOB record and a project consisting of one or more non-DOB records. As in the `corrections_project` table, you only need to specify one `record_id` from a group of `record_ids` that make up a project in order to either add or remove a match.


### Expected corrections file format
| record_id | action | record_id_dob | 
|----------|-------|---------|
|           1    |  add  | 54321    | 
|           1    |  remove |  12345    | 

### Functions to apply corrections
In the following example, the DOB record with ID 12345 matched with two different projects. One project consists of non-DOB records with IDs 1, 2, and 3. The second project consists of non-DOB records with IDs 4 and 5.

record_id | project_record_ids | record_id_dob 
---------- | ---------------- | -------
1 |  {1,2,3} | 12345 
2 | {1,2,3} | 12345 
3 | {1,2,3} | 12345 
4 | {4,5} | 12345 
5 | {4,5} | 12345 

**Remove a match**: A DOB record matched with a verified group of non-DOB records, but they are not referring to the same project.

If the DOB record with ID 12345 should be part of the same project as the non-DOB records with 4 and 5 (and not the one with IDs 1, 2, and 3) you would specify that by removing the incorrect match. You would do so with a correction that looks like:

| record_id | action | record_id_dob | 
|----------|-------|---------|
|           1    |  remove | 12345    | 

This results in:
record_id | project_record_ids | record_id_dob
----------| ---------------- | -------
4 | {4, 5} | 12345 
5 |  {4, 5} | 12345 

**Add a match**: A DOB record did not match with a verified group of non-DOB records, but it is actually referring to the same project.

If a DOB record does not overlap with a non-DOB record but they refer to the same project, you can also add a match. For example, if the DOB record with 54321 does not overlap with records 1, 2, and 3, but still refers to the same project, you would add a correction like:
| record_id | action | record_id_dob | 
|----------|-------|---------|
|           1    |  add | 54321    | 

This results in:
record_id | project_record_ids | record_id_dob
----------|  ---------------- | -------
1 |  {1,2,3} | 12345 
2 | {1,2,3} | 12345 
3 | {1,2,3} | 12345 
1 | {1,2,3} | 54321
2 | {1,2,3} | 54321
3 | {1,2,3} | 54321
4 |  {4, 5} | 12345 
5 | {4, 5} | 12345 
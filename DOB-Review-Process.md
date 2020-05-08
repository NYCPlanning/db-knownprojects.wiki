**NOTE:** In keeping with the request that `development_id` be replaced with `project_id` in the KPDB schema, these instructions will use the term "project" to refer to a cluster of records that really refer to the same "known project." For example, if you verify that all records with `cluster_id` of 14 are related (and thus should have units deduped between records), *all* of these records make up the project with `project_id` 14-1.

***

## Overview

There are two kinds of reviews that we are asking you to do in this phase. The dob_review table contains every match we found between a DOB record and a non-DOB record (or a cluster of records that you verified in the previous review phase). These matches are based on where a DOB record's BBL geometry overlaps with the non-DOB record geometry, as long as the dates are close enough.

Sometimes, a DOB record will spatially overlap with only one thing. In this case, we can *assume* that this match is accurate and move forward with the unit adjustments. In these cases, we set `needs_review` to 0. Because we're still developing our workflow, though, we don't want to make too many assumptions. That is why we are including these matches for you to verify.

In other cases, a DOB record will spatially overlap with **more than one** non-DOB record or verified cluster. In these cases, we cannot make any assumptions about how to automatically count up the units, since we don't know which match is the accurate one (remember that a DOB record cannot accurately match with more than one project). Because there is no automated way for us to move forward, we've set `needs_review` to 1. In these cases, we need you to do more than verify that the match we found is correct. We need you to tell us *which* of the matches is correct, and which are incorrect.

### The difference between `needs_review` and `dob_multimatch`

If a DOB record matched with more than one project,

+ **`needs_review`** will be 1 for *all records in that project cluster*. This is to make it easy for you to identify projects with conflicts. For example, the following query will identify every project that matched with a DOB record, but that DOB record also matched with a different project. This would give you the context you need to tell us which match is the correct one.

```sql
SELECT * FROM dob_review_{VERSION}
WHERE needs_review = 1
```

+ **`dob_multimatch`** will be 1 for *just the DOB record in that project cluster*. Because the DOB records are the only one's you are changing, this is so you can easily identify where we need you to make edits. The following query would give you every DOB match, where the DOB record matched with more than one project. You should be editing every record returned by this query.

It does not include the other records from the project, however, so refer to the previous query to get context information.

```sql
SELECT * FROM dob_review_{VERSION}
WHERE dob_multimatch = 1
```

## Workflow outline

1) **`needs_review = 0`:** If a match does not have the needs_review flag, we simply want you to verify that the DOB matches are accurate. If things look good, we do not need you to change anything before we can move on to counting units.
    * If the DOB job is matched with the correct project, leave it as is
    * If the DOB job is matched with a project incorrectly, change the `incorrect_match` value from 0 to 1
    * If the DOB job is *not* matched with a project that it should be, change the `project_id` of the record. Make sure to still set `incorrect_match` values to 1 for every wrong match!

2) **`needs_review = 1`:** Clusters that do have the needs_review flag must be reviewed before we can do any automated unit counting. These clusters contain at least one DOB record with a `dob_multimatch` flag. This means that the DOB job overlapped with more than one cluster, and we need you to tell us which of these clusters (if any) it actually relates to.
    * For the accurate cluster, leave `incorrect_match` as 0
    * For the inaccurate cluster match, change the `incorrect_match` to 1
    * If none of the cluster matches are accurate for this DOB job, then change all `incorrect_match` to 1

### How do you know you are done with your review

+ Check that every DOB job with a `dob_multimatch` flag has no more than one record with a 0 `incorrect_match`
+ You've looked at all clusters with `needs_review = 1`, and all of the DOB records in those clusters have an accurate `project_id` and `incorrect_match` value

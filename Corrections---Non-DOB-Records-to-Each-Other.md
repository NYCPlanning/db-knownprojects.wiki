## Overview: 
This is the process to identify related projects from different source tables using spatial-overlap. Project relations are created in [`_project_record_ids.sql`](https://github.com/NYCPlanning/db-knownprojects/blob/dcb9b2ad37c42ffb92e05a99d5691b06a565c87f/knownprojects_build/sql/_project_record_ids.sql). 
> Note: `DOB`, `Neighborhood Study Rezoning Commitments`, `Future Neighborhood Studies` are excluded from the spatial-overlap process and will be added later

### File Review

The corrections for Non-DOB records can be recorded in the [corrections_project.csv](https://github.com/NYCPlanning/db-knownprojects-data)/[corrections](https://github.com/NYCPlanning/db-knownprojects-data/tree/main/corrections) found in the db-knownprojects-data repo. The files needed to be reviewed in the KPDB output are:

* `review_project.shp, review_project.csv` taking a close look at the `dummy_id` which refers to the cluster ID of the projects and the `record_id` which refers to the record that will need to be reassigned or combined. 
* `corrections_project.csv` is the file in which any necessary corrections are updated and applied in the pipeline.

## Manual Review Methodology
The purpose of the manual cluster reviews is to identify records from the multiple datasources are indeed referring to the same project and complimentary in their information on the same project. Or is the spatial overlaps between the records simply coincidental and therefore should be separated into different clusters or thereby creating new clusters by themselves. In the second case, we call this a **reassignment of clusters** has occurred. In some cases, the geometry overlapping is due to an incorrect geometry or bbl. Then an additional step of correcting those geometry will take place by either correcting the [source files](https://github.com/NYCPlanning/db-knownprojects/wiki#data-sources) or the record will need to be updated in ZAP. The cluster review is a crucial step in which reviewers should ensure as a later in KPDB process deduplication of the units to avoid over-counting of units. 

### Review Strategies
  
Redundant information should also be removed in this process. Possible redundancy includes but not limited to 1. Planner added projects now an official application is filed. 2. Multiple DCP application coexists with the same project and often the most updated record should be removed in this case. 
- Remove projects that do NOT have any residential component. e.g. parking rezoning. 
- the overlapping geometry may be a larger rezoning that envelopes multiple independent projects. In this case, it is determined that projects should be separated therefore 'declustered'. 

## Instructions:
### Expected corrections file format
| record_id | action | record_id_match| 
|----------|-------|---------|
|          9    | reassign | 11 |
|           7    | reassign |     NULL    |
|          8    | combine  | 12 |
| 3, 4         | reassign | NULL |
| 1, 2         | reassign | 10 |

### Schema
| Field | Value | 
|----------|-------|
| record_id| record_id or comma-separated list of record_ids to get reassigned to or combined with another project|
| action   | `combine`/`reassign` |
|record_id_match| any record_id from the project that you want to either combine with or reassign to (can be `NULL`)|

> Note: if record_id_match is `NULL`(leave as blank in csv or excel), it's indicating that we will create a new stand-alone project

## How does it work?
### Example of matched records (`_project_record_ids` table):

| project_record_ids |
|------------|
| `{1,2,3,4}`  |
| `{5,6,7,8}`  |
| `{9,10,11}`  |

### **Reassign**: removing a record from one group of matched records to another. 
For example

| record_id | action | record_id_match| 
|----------|-------|---------|
|           7    | reassign |     2    |

results in:

| project_record_ids|
|------------|
| `{1,2,3,4,7}`  |
| `{5,6,8}`  |
| `{9,10,11}`  |

This can also be used to separate out a record into a stand-alone project. 
For example

| record_id | action | record_id_match| 
|----------|-------|---------|
|           7    | reassign |     NULL    |

results in:

| project_record_ids |
|------------|
| `{1,2,3,4}`  |
| `{5,6,8}`  |
| `{9,10,11}`  |
| `{7}` |

This action can also reassign multiple record_ids from a given project simultaneously. 
For example

| record_id | action | record_id_match| 
|----------|-------|---------|
|           7, 8    | reassign |     2    |

results in:

| project_record_ids|
|------------|
| `{1,2,3,4,7,8}`  |
| `{5,6}`  |
| `{9,10,11}`  |

If record_id_match is NULL, can also be used to separate out multiple records into a stand-alone project. 
For example

| record_id | action | record_id_match| 
|----------|-------|---------|
|           7, 8    | reassign |     NULL    |

results in:

| project_record_ids |
|------------|
| `{1,2,3,4}`  |
| `{5,6}`  |
| `{9,10,11}`  |
| `{7,8}` |

### **Combine**: Merging two, distinct groups of matched records. This means that they refer to the same project.
For example

| record_id | action | record_id_match| 
|----------|-------|---------|
|           7    | combine |     2    |

results in:

| project_record_ids |
|------------|
| `{1,2,3,4,5,6,7,8}`  |
| `{9,10,11}`  |

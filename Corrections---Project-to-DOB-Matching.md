## Overview:
This is the process to identify related DOB records to other projects from different source tables using spatial-overlap.

> Note: `Neighborhood Study Rezoning Commitments` and `Future Neighborhood Studies` are excluded from this process and will be added later

### Expected corrections file format
| record_id | action | record_id_dob | 
|----------|-------|---------|
|           1    |  add  | 54321    | 
|           1    |  remove |  12345    | 

### Functions to apply corrections
Example matches
record_id | project_record_ids | record_id_dob 
---------- | ---------------- | -------
1 |  {1,2,3} | 12345 
2 | {1,2,3} | 12345 
3 | {1,2,3} | 12345 
4 | {4, 5} | 12345 
5 | {4, 5} | 12345 

**Remove a match**: A DOB record matched with a verified group of non-DOB records, but they are not referring to the same project.
For example,
| record_id | action | record_id_dob | 
|----------|-------|---------|
|           1    |  remove | 12345    | 

should result in:
record_id | project_record_ids | record_id_dob
----------| ---------------- | -------
4 | {4, 5} | 12345 
5 |  {4, 5} | 12345 

**Add a match**: A DOB record did not match with a verified group of non-DOB records, but it is actually referring to the same project.
For example,
| record_id | action | record_id_dob | 
|----------|-------|---------|
|           1    |  add | 54321    | 

should result in:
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
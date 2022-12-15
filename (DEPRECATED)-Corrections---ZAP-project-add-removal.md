## About
The ZAP project add/removal process is newly created in 2021 to replace the previous ZAP filtering logic based on keyword search (see branch 2020). The current process relies on manual review of each relevant record to decide if a record should be included (add) or excluded (remove) from the final KPDB output instead of using a textual filter that leads to uncertainties. We are expecting simplified `dcp_application` zap extract process and improved overall data quality.

## Schema - `corrections_zap.csv`
| record_id | action | date  | editor | notes |
| ---------  |  ------  | -----------  | -----   | ------ |
| PK12345  | add       | 2021/03/18 | HED | please include this record |
| PK12345  | remove | 2021/03/18 | HED | please do not this record |

```sql
CREATE TABLE corrections_zap (
    record_id text,
    action text,
    editor text,
    date text,
    notes text
);
```
> Note that `corrections_zap` is only used for identifying if a **ZAP** record should be added/removed from the final KPDB. For records from **all other sources**, please use `corrections_main` to record removal of projects

## Logic
0. Before we decide add/remove of each record, we assign 3 flags to each record:
  - `flag_year=1` if the record has a certified referred date after 2010 or date is unknown
  - `flag_resid_units=1` if the record has residential units (this flag is inform)
  - `flag_status=1` if the record has status code not in `Record Closed|Terminated|Withdrawn`
1. If a record as `add` as `action` in `corrections_zap`, then definitely add (include) this record in KPDB
2. If a record as `remove` as `action` in `corrections_zap`, then definitely remove (exclude) this record in KPDB
3. If a record is not included in `corrections_zap`, then only add this record if it satisfies:
  - `flag_year=1` AND
  - `flag_status=1`


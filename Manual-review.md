Get manual correction records that are not unique

> `WITH needverification as (`
> `SELECT record_id, field, COUNT(*) FROM kpdb_corrections."latest" GROUP BY record_id, field ORDER BY count DESC)`
> `SELECT * FROM needverification WHERE count > 1;`

Check where manual corrections did not get applied

> `SELECT a.*, b.project_id as currentvalue`
> `FROM kpdb_corrections.latest a, kpdb."2020" b`
> `WHERE a.record_id=b.record_id`
> `AND a.field = 'project_id'`
> `AND project_id <> new_value;`

Future Neighborhood Studies are being zeroed out #175

> `SELECT * FROM kpdb."2020" WHERE source =  'Future Neighborhood Studies' and units_net <> units_gross;`
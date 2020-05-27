Get manual correction records that are not unique

> `WITH needverification as (`
> `SELECT record_id, field, COUNT(*) FROM kpdb_corrections."latest" GROUP BY record_id, field ORDER BY count DESC)`
> `SELECT * FROM needverification WHERE count > 1;`

Check where manual corrections did not get applied

`> `SELECT a.*, b.project_id as currentvalue``
`> `FROM kpdb_corrections.latest a, kpdb."2020" b``
`> `WHERE a.record_id=b.record_id``
`> `AND a.field = 'project_id'``
`> `AND project_id <> new_value;``

Check where projects did not get added from manual research

`SELECT * FROM kpdb_corrections.latest WHERE field = 'add' AND record_id NOT IN (SELECT DISTINCT record_id FROM kpdb."2020");`

Check where projects did not get removed from manual research

`SELECT * FROM kpdb_corrections.latest WHERE field = 'remove' AND record_id IN (SELECT DISTINCT record_id FROM kpdb."2020");`

Check where project ids do not agree with manual first and second rounds of reviews

> SELECT a.source, a.record_id, a.project_id as combined_proj_id, b.project_id as kpdb_proj_id, b.units_gross, b.units_net FROM combined a
> JOIN kpdb."2020" b
> ON a.record_id = b.record_id
> WHERE 'p'||a.project_id <> b.project_id;

Future Neighborhood Studies are being zeroed out [#175](https://github.com/NYCPlanning/db-knownprojects/issues/175)

> `SELECT * FROM kpdb."2020" WHERE source =  'Future Neighborhood Studies' and units_net <> units_gross;`
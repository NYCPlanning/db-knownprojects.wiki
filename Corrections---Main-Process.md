## Table of Content

+ [About](#About)
+ [Schema](#schema---corrections_maincsv)
+ [Types of Corrections](#types-of-corrections)
   + [Updating Existing Record](#update-the-value-of-an-existing-record)
   + [Removing a Record](#remove-a-record)
   + [Adding a Record](#add-a-record)
+ [Planner added Projects](#planner-added-projects)
+ [Correcting geometries](#correcting-geometries)
+ [Incorporating the research](#incorporating-the-research)

## About
Sometimes source data will be incorrect or incomplete.  Before publishing KPDB, research teams conduct an extensive manual research effort to review, verify, and correct data. 

Records are added to the Correction table to edit an attribute of an existing record.  The `corrections_main` table is also used to to exclude records. By capturing the old attribute value, it is easy to keep track of the original, pre-edited data.  Additionally, a value is only overwritten if the `old value` matches the current value for the specified field. Therefore, if the source data is updated between versions, erroneous corrections won't be applied.

## Schema - `corrections_main.csv`

record_id | field | old value | new value | editor | date | record_name | Notes
-- | -- | -- | -- | -- | -- | -- | --
Unique ID of the project | Field where the value needs to be updated | Value that needs to be changed | New value | Name of person who made the edit | Date the edit was made | Name of the record | Notes from the editor

```sql
CREATE TABLE corrections_main(
    record_id text,
    field text,
    old_value text,
    new_value text,
    editor text,
    date text,
    record_name text,
    notes text
);
```
It is important that the editor input the `record_id`, field, and old value values **exactly** as they appear in KPDB, including any capitalization and special characters.  KPDB field names and descriptions can be found [here](https://github.com/NYCPlanning/db-knownprojects/wiki/KPDB-Schema). Additionally, record_id + field must be unique within the Correction table.  If there are instances where record_id + field are not unique, we will not ingest the data.

## Types of Corrections

Below describes what types of corrections can be made via the `corrections_main` table, and gives an example of how to make each correction.  If you'd like to make a correction that is not described, please reach out to Data Engineering.

### Update the value of an existing record

A value is incorrect or missing and you know the correct information, so you'd like it to be reflected in the final output.
record_id | field | old value | new value | editor | date | record_name | Notes
-- | -- | -- | -- | -- | -- | -- | --
P2015R0339| units_gross | 200 | 180 | baiyue| 4/20/2020| | some comments
P2015R0339| units_gross | | 180 | baiyue| 4/20/2020| | filling in missing unit count

### Remove a record

You do not want the record to be included in KPDB or any clustering logic. 
> Note: as of 2021, all zap add/removals should be recorded in `corrections_zap` instead of `corrections_main`

record_id | field | old value | new value | editor | date | record_name | Notes
-- | -- | -- | -- | -- | -- | -- | --
12123424| remove | | | baiyue| 4/20/2020| Stanley Avenue and Glen Avenue  | some comments

## Dependent variables

Sometimes the value in one field is dependent on another value.  It's important to keep these dependencies in mind as you're updating values. For related fields that aren't automatically adjusted, you will want to also provide corrections to these fields so that they're in-sync.

Corrected fields | Fields affected downstream | Related fields that **aren't** automatically adjusted
--|--|--
Date | | Phasing proportions
Status | | Phasing proportions
Phasing proportions | Counts of units in each phase | 
Geometry | Assignment of record to a project (see note), borough | 
Gross units | Net units, counts of units in each phase | 

> NOTE: If a geometry correction results in a new overlap between records, the default assumption is that these records are part of the same project. If you correct a geometry in a way that causes an overlap, but the record refers to a different project than the overlapping records, you will need to account for this exception in the corrections_project table. For example, let's say you modify geometry in a way that causes an overlap, but the record getting the new geometry is actually a stand-alone project. You would add a row to corrections_project where `record_id` is the record with the new geometry, `action` is `reassign`, and `record_id_match` is `NULL`.

# Planner-Added Projects

There are instances when a Planner knows about a future housing project that is not captured in any of the input sources.  When this happens, a record is created within the Planner-Added Projects table.  The layout of the Planner-Added Projects table is outlined [here](https://github.com/NYCPlanning/db-knownprojects/wiki/Planner-added-projects-table-schema). It is important that the `record_id` is unique throughout the table. If there is a corresponding geometry in the geometry corrections shapefile (see the next section for description), make sure that the geometry record and the Planner-Added Projects record have the same `record_id` so we can link them.  Additionally, it is important that every relevant component is filled out for a record.

Only new records should be added to and edited within the Planner-Added Projects table.  Planner-Added Project records that are already within KPDB should be considered as "locked in."  Edits to these existing records should be done in the manual corrections table.  Only new records in the Planner-Added Projects table will be appended to the final KPDB.

# Correcting geometries

If the spatial data for a record is incorrect or missing, you can correct or create the geometry by supplying a shapefile.  The shapefile should have two components: `record_id` and corrected geometry.

There are several tools that you can use to create this shapefile, including: [geojson.io](http://geojson.io/#map=2/20.0/0.0), [Carto](https://carto.com/help/tutorials/creating-an-empty-dataset/), and [ArcMap](https://desktop.arcgis.com/en/arcmap/10.6/manage-data/shapefiles/creating-a-new-shapefile.htm).

The geometry from this file will overwrite the geometry of the record with a matching `record_id` in the original file, *regardless of if the geometry has changed in the source data between versions*.  If, after editing the geometry of a record, the record should **NOT** be assigned to the same project as overlapping records, do not forget to specify this exception in `corrections_project`.

# Incorporating the research
The table `corrections_main` is just one of the five research tables. For complete descriptions of the others, see:
+ [`corrections_zap`](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---ZAP-project-add-removal)
+ [`corrections_project`](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---Non-DOB-Records-to-Each-Other)
+ [`corrections_dob_match`](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---Project-to-DOB-Matching)
+ [Planner-added projects](https://github.com/NYCPlanning/db-knownprojects/wiki/Planner-added-projects-table-schema)

After the research is complete and the five tables are returned to Data Engineering, we will rerun the KPDB build-process with the new corrections data. This will:

1) Include any new planner-added projects or ZAP projects newly flagged as `add` in `corrections_zap`
2) Remove any records flagged as "remove" in either `corrections_main` or `corrections_zap`
3) Apply the new values and geometries from `corrections_main` and shapefile  
4) Identify projects by finding overlapping non-DOB records, then making adjustments to the lists of overlapping records using `corrections_project`. In cases where the geometries got corrected in a way that creates overlaps, we reassign records to the same project as overlapping records unless otherwise specified in `corrections_project`
5) Identify overlaps between DOB records and non-DOB records, then use `corrections_dob_match` to assign these DOB records to projects. DOB records will get assigned to a project if a match is not flagged as `remove` in `corrections_dob_match`, or if a new match is specified as an `add` in `corrections_dob`.
6) Calculate borough field based on corrected geometries.
7) Run the units_net calculation based on corrected units_gross and corrected project assignments.
8) Overwrite units_net calculation using any records in `corrections_main` where `field = 'units_net'`
9) Calculate the phased units by multiplying the corrected phasing proportions with the corrected units net.

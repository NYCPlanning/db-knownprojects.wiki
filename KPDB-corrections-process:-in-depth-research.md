Sometimes source data will be incorrect or incomplete.  Before publishing KPDB, research teams conduct an extensive manual research effort to review, verify, and correct data. In this final phase of manual review, researchers review the KPDB in the final schema and provide corrections and additions via 3 tables.

# Table of Content

+ [Corrections Table](#correction-table)
  + [Corrections Table Schema](#table-schema)
  + [Type of Corrections](#types-of-corrections)
    + [Updating Existing Record](#update-the-value-of-an-existing-record)
    + [Removing a Record](#remove-a-record)
    + [Adding a Record](#add-a-record)
+ [Planner added Projects](#planner-added-projects)
+ [Correcting geometries](#correcting-geometries)
+ [Incorporating the research](#incorporating-the-research)

# Correction table

Records are added to the Correction table to edit an attribute of an existing record.  The Correction table is also used to add records that were not initially included in the subset of data, exclude records, or group existing records into a project by modifying the `project_id`.  By capturing the old attribute value, it is easy to keep track of the original, pre-edited data.  Additionally, a value is only over written if the `old value` matches the current value for the specified field. Therefore, if the source data is updated between versions, erroneous corrections won't be applied.

## Table schema

record_id | field | old value | new value | editor | date | record_name | Notes
-- | -- | -- | -- | -- | -- | -- | --
Unique ID of the project | Field where the value needs to be updated | Value that needs to be changed | New value | Name of person who made the edit | Date the edit was made | Name of the record | Notes from the editor

It is important that the editor input the `record_id`, field, and old value values **exactly** as they appear in KPDB, including any capitalization and special characters.  KPDB field names and descriptions can be found [here](https://github.com/NYCPlanning/db-knownprojects/wiki/KPDB-Schema). Additionally, record_id + field must be unique within the Correction table.  If there are instances where record id + field are not unique, we will not ingest the data.

## Types of Corrections

Below describes what types of corrections can be made via the Correction table, and gives an example of how to make each correction.  If you'd like to make a correction that is not described, please reach out to Data Engineering.

### Update the value of an existing record

A value is incorrect or missing and you know the correct information, so you'd like it to be reflected in the final output.
record_id | field | old value | new value | editor | date | record_name | Notes
-- | -- | -- | -- | -- | -- | -- | --
PK201932| units_gross | 200 | 180 | baiyue| 4/20/2020| | some comments

record_id | field | old value | new value | editor | date | record_name | Notes
-- | -- | -- | -- | -- | -- | -- | --
PK201932| units_gross | | 180 | baiyue| 4/20/2020| | filling in missing unit count

### Remove a record

You do not want the record to be included in KPDB or any clustering logic.  In the record name column include the name of the source dataset.
record_id | field | old value | new value | editor | date | record_name | Notes
-- | -- | -- | -- | -- | -- | -- | --
PK201932| remove | | | baiyue| 4/20/2020| dcp_applications  | some comments

### Add a record

There's a record in the source data that didn't make its way into the final KPDB and you'd like to have it included.  In the record name column include the name of the source dataset.
If you're adding a record during the third phase of manual research and the record should be part of a cluster, be sure to include the `project_id` in a separate corrections table row.

record_id | field | old value | new value | editor | date | record_name | Notes
-- | -- | -- | -- | -- | -- | -- | --
PK20302| add | | | baiyue| 4/20/2020| dcp_applications | some comments

## Dependent variables

Sometimes the value in one field is dependent on another value.  It's important to keep these dependencies in mind as you're updating values.  If you update a value that has a dependency, make sure you update the related variables so that things remain in sync, and columns stay logically consistent.

Component | Dependencies
-- | --
Phasing proportions | Date and status
Units built within each phase | Phasing proportions
Project ID | Geometry (for all records) and date (for DOB records)
Units net | Units gross and Project ID
Borough | Geometry

# Planner-Added Projects

There are instances when a Planner knows about a future housing project that is not captured in any of the input sources.  When this happens, a record is created within the Planner-Added Projects table.  The layout of the Planner-Added Projects table is outlined [here](https://github.com/NYCPlanning/db-knownprojects/wiki/Planner-added-projects-table-schema). It is important that the Record ID is unique throughout the table. If there is a corresponding geometry in the Correcting geometries shapefile (see the next section for description), make sure that the geometry record and the Planner-Added Projects record have the same Record ID so we can link them.  Additionally, it is important that every relevant component is filled out for a record.

Only new records should be added to and edited within the Planner-Added Projects table.  Planner-Added Project records that are already within KPDB should be considered as "locked in."  Edits to these existing records should be done in the manual corrections table.  Only new records in the Planner-Added Projects table will be appended to the final KPDB.

# Correcting geometries

If the spatial data for a record is incorrect or missing, you can correct or create the geometry by supplying a shapefile.  The shapefile should have two components: Record ID and corrected geometry.

There are several tools that you can use to create this shapefile, including: [geojson.io](http://geojson.io/#map=2/20.0/0.0), [Carto](https://carto.com/help/tutorials/creating-an-empty-dataset/), and [ArcMap](https://desktop.arcgis.com/en/arcmap/10.6/manage-data/shapefiles/creating-a-new-shapefile.htm).

The geometry from this file will overwrite the geometry of the record with a matching record ID in the original file, *regardless of if the geometry has changed in the source data between versions*.  If, after editing the geometry of a record, the record should be assigned to a project with overlapping records, don't forget to add the correct Project ID to the Correction table. In these cases, you would be adding a row to the corrections table where `field` is `project_id`.

# Incorporating the research

After the research is complete and the three tables are returned to Data Engineering, we will:

1) Append the planner added projects to the KPDB
2) Remove and add records based on records in the Correction table
3) Apply the new values and geometries from the Correction table and shapefile  
4) Rerun the units_net calculation based on new units_gross and project ID values

**Please note that no spatial clustering is done after the third phase of research. To assign records to a specific project, the reviewer must explicitly specify the project_id.**

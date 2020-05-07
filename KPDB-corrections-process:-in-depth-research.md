Sometimes source data will be incorrect or incomplete.  Before publishing KPDB research teams conduct an extensive manual research effort to review, verify, and correct data. In this final phase of manual review researchers review the KPDB data in the final schema and feedback corrections and additions via 3 tables. 

# Correction table
Records are added to the Correction table to edit an attribute of an existing record.  The Correction table is also used to add existing record that were not initially included in the subset of data, exclude record, or group a record with a set of records.  By capturing the old value it is easy to keep track of what the original value was.  Additionally, a value is only over written if the old value matches the current value in the field; therefore, if the original data is updated between versions erroneous corrections won't be applied. 

## Table schema:
record id | field | old value | new value | editor | date | record name | Notes
-- | -- | -- | -- | -- | -- | -- | --
Unique ID of the project | Field where the value needs to be updated | Value that needs to be changed | New value | Name of person who made the edit | Date the edit was made | Name of the record | Notes from the editor

It is important that the editor input record id, field, and old value values exactly as they appear in KPDB, including any capitalization and special characters.  KPDB field names and descriptions can be found [here](https://github.com/NYCPlanning/db-knownprojects/wiki/KPDB-Schema). Additionally, record id + field must be unique within the Correction table.  If there are instances where record id + field are not unique we will not ingest the data.

## Types of Corrections:

Below describes what types of corrections can be made via the Correction table and gives an example of how to make the correction.  If you'd like to make a correction that is not described, please reach out.

**Update the value of an existing record**
A value is incorrect or missing and you know the correct information, so you'd like it to be reflected in the final output.
record id | field | old value | new value | editor | date | project name | notes
-- | -- | -- | -- | -- | -- | -- | --
PK201932| units_gross | 200 | 180 | baiyue| 4/20/2020| | some comments

record id | field | old value | new value | editor | date | project name | notes
-- | -- | -- | -- | -- | -- | -- | --
PK201932| units_gross | | 180 | baiyue| 4/20/2020| | some comments

**Remove a record**
You do not want the record to be included in KPDB or any clustering logic.
record id | field | old value | new value | editor | date | project name | notes
-- | -- | -- | -- | -- | -- | -- | --
PK201932| remove | | | baiyue| 4/20/2020| | some comments

**Add a record** 
There's a record in the source data that didn't make its way into the final KPDB and you'd like to have it included.
**If you're adding a record during the third phase of manual research and the record should be part of a cluster, be sure to include the project ID in a separate record 
record id | field | old value | new value | editor | date | project name | notes
-- | -- | -- | -- | -- | -- | -- | --
PK20302| add | | | baiyue| 4/20/2020| | some comments

## Dependent variables:

Sometimes the value in one field is dependent on another value.  It's important to keep these dependencies in mind as you're updating values.  If you update a value that has a dependency, make sure you update the related variables so that things remain in sync.

Component | Dependencies
-- | --
Phasing proportions | Date and status
Units built within X years | Phasing proportions
Project ID | Geometry for all records and date for DOB matches

# Planner Added Projects
There are instances when a Planner knows about a future housing project that is not captured in any of the input sources.  When this happens, a record is created within the Planner Added Projects table.  The layout of the Planner Added Projects table is outlined [here](https://github.com/NYCPlanning/db-knownprojects/wiki/KPDB-Schema). It is important that the Record ID is unique throughout the table and that if there is a corresponding geometry in the Correcting geometries shapefile that the two records have the same Record ID.  Additionally, it is important that every relevant component is filled out for a record.

# Correcting geometries
If the spatial data for a record is incorrect or missing you can correct or create the geometry by supplying a shapefile with the Record ID and correct geometry.  The shapefile should have two components: Record ID and geometry.

There are several tools that you can use to create this shapefile, including: [geojson.io](geojson.io), [Carto](https://carto.com/help/tutorials/creating-an-empty-dataset/), and [ArcMap](https://desktop.arcgis.com/en/arcmap/10.6/manage-data/shapefiles/creating-a-new-shapefile.htm).

The geometry from this file will overwrite the geometry of the record with a matching record ID in the original file, regardless if the geometry has changed in the source data between versions.  If after editing the geometry of a record the record should be grouped with a set of other records don't forget to add the correct Project ID	to the Correction table.

# Incorporating the research
After the research is complete and the three tables are returned the team
1) Appends the planner added projects to the KPDB
2) Applies the new values and geometries from the Correction table and shapefile  
3) Reruns the units_net calculation based on new units gross and project ID values
*please note that no spatial clustering is done after the third phase of research


**Everything below this is old.  If the text below is no longer relevant please delete.  If we need it where should it go?**

Correction/Update Type | Means to correct | Next steps
-- | -- | --
Updating project information in non-planner added sources | Corrections table | none
Confirming project clustering for geographically overlapping projects | Cluster Table 1 + 2; may need another review type for DOB overlaps with records in other sources that are not otherwise parts of "clusters" | Confirm; Include planner inputs from last year in Round 1; EDM to provide recommendation on DOB overlaps for "non-clusters"
Adding project clustering for projects with IDs not caught in Cluster Tables | Corrections table in (tentatively) Round 3 of review | none
Excluding project overlaps for projects with IDs not caught in Cluster Tables | Corrections table in (tentatively) Round 3 of review | none
Adding project overlaps for projects without IDs (new planner added projects)  not caught in Cluster Tables | Planner-added projects table using cluster/subcluster fields | none
Excluding project overlaps for projects without IDs (new planner added projects) not caught in Cluster Tables | Should not happen through improved planner-added projects process | none
Editing geometry of project not at the source.      Correcting project BBL. Possible change types:   - remove BBL (simple removal or due to transfer of dev rights)   - add BBL   - merge BBLs into new lot   - subdivide BBL into new lots   - BBL ID change/alias (most often with condo lots) | To be determined | To be prompted to discuss by EDM
Including projects from DOB/ZAP which were excluded in initial processing | For Zap- have planners update Zap; for DOB add a "planner added project" | none
Excluding project which was included in initial processing | Corrections table | none
Updating previous year's planner-added projects | Planner-added projects | none
Adding new planner-added projects | Planner added projects | none
Omiting planner-added projects (previous years and this year) | Planner-added projects table (add new "Omit" boolean and "Reason for Omissions" with validated inputs) | none
Planner review of Zap unit count | Corrections table, using as reference KPDB prelim output with added fields "ZAP unit count" and "ZAP unit count source" in addition to KPDB unit count that represents corrected units | EDM to discuss process with HED to ensure similarity with Housing DB process currently being developed, then to be revisited.
Planner review of Zap projects more broadly (e.g. phasing) | To be discussed | Discuss - how to flag projects that need review? Do they need to review anything besides ZAP? Need to have longer discussion about phasing
CP/HED corrections or changes to planner inputs | Planner-added projects table for planner-added projects | none


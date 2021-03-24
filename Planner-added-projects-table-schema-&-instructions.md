# Planner-Added Projects

There are instances when a Planner knows about a future housing project that is not captured in any of the input sources.  When this happens, a record is created within the Planner-Added Projects table.  The layout of the Planner-Added Projects table is outlined below. It is important that the `record_id` is unique throughout the table. If there is a corresponding geometry in the [geometry corrections shapefile](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---Main-Process#correcting-geometries), make sure that the geometry record and the Planner-Added Projects record have the same `record_id` so we can link them.  Additionally, it is important that every relevant component is filled out for a record.

Only new records should be added to and edited within the Planner-Added Projects table.  Planner-Added Project records that are already within KPDB should be considered as "locked in."  Edits to these existing records should be done in the [`corrections_main`](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---Main-Process) table.  Only new records in the Planner-Added Projects table will be appended to the final KPDB.

Field | Definition
-- | --
Record ID | The unique ID of the record
Name | The name of the project as provided by the source
Borough | The borough the project is located within
Status | The current phase of the project
Units gross | The proposed number of units associated with the project as reported in the source data
Portion built within 5 years | The portion of the project should be completed within the next 5 years
Portion built within 5-10 years | The portion of the project that should be completed within the next 10 years
Portion built after 10 years | The portion of the project that should be completed sometime after 10 years from this year
Phasing assumption rational | The planner’s rationale for the timeline of a project
Phasing: Assumed or Known | Boolean.  True if the phasing assumptions are known
NYCHA | Boolean. True if this is a NYCHA project
Group Quarters | Boolean. True if this is a Group Quarters project
Senior Housing | Boolean. True if this is a Senior Housing project
Assisted Living | Boolean. True if this is an Assisted Living project
Inactive | Flag to indicate if the project is inactive or not. If we do not include DOB inactive jobs we will exclude this field
Project ID | ID the groups records together into a single project
Omit | Boolean. True if this project should not be included in KPDB
Omission reason | Reason for omitting the record
Lead planner name | Name of the lead planner
Editor | Name of person who added the record into the planner added projects table
Planner notes | Additional notes from the planner
Date | Date the project was added

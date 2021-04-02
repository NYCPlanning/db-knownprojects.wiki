# Description of tables in the knownprojects build environment

## Source tables
The following source tables are pre-processed and loaded from DigitalOcean. Raw data for all non-ZAP sources, along with their preprocessed versions, are available in the private repo [db-knownprojects-data](https://github.com/NYCPlanning/db-knownprojects-data).
+ **`dcp_projects`:**
+ **`dcp_projectactions`:**
+ **`dcp_projectbbls`:**
* **`dcp_housing`:** A copy of the [housing database](https://github.com/NYCPlanning/db-developments)
* **`dcp_knownprojects`:** KPDB from previous release
* **`dcp_n_study`:** Neighborhood study rezoning commitment input data
* **`dcp_n_study_future`:** Input data for future neighborhood studies
* **`dcp_n_study_projected`:** Input data for Neighborhood Study Projected Development Sites
* **`dcp_planneradded`:** Contains projects manually identified by planners. For more information, see the [planner-added project instructions](https://github.com/NYCPlanning/db-knownprojects/wiki/Planner-added-projects-table-schema-&-instructions).
* **`edc_projects`:** EDC projected projects source data
* **`esd_projects`:** Empire State Developments projected projects source data
* **`hpd_pc`:** HPD projected closings source data
* **`hpd_rfp`:** HPD Requests For Proposals source data. Has one record per BBL.

## Intermediate tables
* **`dcp_application`:** Pulls fields from the three ZAP input tables to create all fields necessary for KPDB. Also includes several flags to aid in the [ZAP review process](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---ZAP-project-add-removal). Zap records are excluded if they have a status of "record closed," "terminated," or "withdrawn." Includes projects from after 2010 or from an unspecified date. Projects with a clear indication of residential components are flagged for review. Other flags indicate whether a project existed in the previous version of KPDB, and whether the project was explicitly added/removed via the `corrections_zap` table.
* **`dcp_housing_poly`:** Housing database with formatted dates, BBL geometries, phasing, and boolean flags. Created in [dcp_housing.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/dcp_housing.sql).
   - Excludes demolitions and withdrawn jobs.
   - For class A, exludes jobs with no residential unit change, 
alterations removing units, and jobs where the proposed 
residential units are 0.
   - For class B, and record with positive initial or proposed
units are included. These records only provide context for DOB
match review, and get excluded from the final KPDB output.
   - Polygon geometries come from a join with mappluto on BBL, primarily, and a spatial join secondarily.

* **`combined`:** Contains a combination of input data with a shared schema. For several 
    data sources, this involves joining on BBL with dcp_mappluto_wi to get lot-level
    polygon geometry. For some input datasets, a rows get collapsed to the level of
    a project. In these cases, the unique IDs for input data rows get stored in 
    the field `record_id_input` as an array. If no collapsing was necessary (i.e. 
    each project a single record in the a given source data table), the `record_id_input`
    array only contains the `record_id`. In cases where there is no unique project-level
    ID, the `record_id` gets assigned from a hash of the `uids` in `record_id_input`.
    This table contains standardized of statuses, initial phasing assumptions,
    and boolean flags. Created in [combine.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/combine.sql).
* **`_project_record_ids`:** This is the initial table of project inputs (groups of record_ids that refer to the
    same project). They are identified by finding spatial overlaps between non-DOB records,
    forming arrays of individual `record_ids`, called
    `project_record_ids`. Two of the neighborhood study sources are not
    included, as units from these sources do not deduplicate with other sources. The table is initially created in [_project_record_ids.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/_project_record_ids.sql). If there are corrections in `corrections_project`, these get applied to move `record_ids` between projects after the 
    initial identification of spatial overlaps in [correct_projects.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/correct_projects.sql). This table then gets used to create `review_project` (see 
    below) for review. 
* **`project_record_ids`:** This is the final table of `project_record_ids`. It includes everything in `_project_record_ids`, with DOB records 
    added. The `dcp_housing` `record_ids` get added to the arrays in `_project_record_ids`,
    as long as they haven't been tagged for removal in `corrections_dob`. Additional DOB to non-DOB matches get added if they're flagged as 
    `add` in the `correction_dob` table. This table also includes stand-alone projects (an array consisting of a single `record_id`). These 
    include `dcp_housing` records and `combined` records that did not match with other records in the two stages of identifying 
    spatial overlaps. Created in [project_record_ids.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/project_record_ids.sql)

* **`deduped_units`:** This table contains results from the automatic deduplication of units in [dedup_units.py](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/python/dedup_units.py). Units get subtracted within a project based on the following hierarchy, where units from lower-number sources get subtracted from units with higher-number sources.
   ```
   hierarchy = {
        "DOB": 1,
        "HPD Projected Closings": 2,
        "HPD RFPs": 3,
        "EDC Projected Projects": 4,
        "DCP Application": 5,
        "Empire State Development Projected Projects": 6,
        "Neighborhood Study Rezoning Commitments": 7,
        "Neighborhood Study Projected Development Sites": 8,
        "DCP Planner-Added Projects": 9,
    }
    ```

* **`_kpdb`:** Contains all records from `combined` except for DOB records containing only class B units. Joined onto these records are the deduplicated `units_net` from `deduped_units`. This field gets multiplied by phasing proportions to calculate phased unit counts. Created in [create_kpdb.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/create_kpdb.sql).

## Review tables
* **`review_project`:** Contains records from `combined`, excluding those from sources DOB, Neighborhood Study Rezoning Commitments, and 
    Future Neighborhood Studies. Joined onto these records are the `project_record_ids` identified in the table `_project_record_ids`. This 
    table has a boolean flag indicating cases where records are part of a multi-record project (identified from spatial overlap). Also 
    includes a boolean flag indicating missing geometry. This is because geometries to not get exported in the CSV versions of this table. 
    Created in [review_project.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/review_project.sql).
* **`_review_dob`:** Contains spatially-overlapping DOB and non-DOB records from `combined` (excluding those from Neighborhood Study Rezoning 
    Commitments and Future Neighborhood Studies). In cases where the non-DOB record is part of a multi-record project, all other records 
    associated with that project are also included. There are several boolean flags in this table to aid in review. The field `dob_multimatch` 
    is 1 for DOB records that overlap with more than one project. All non-DOB records in these projects get flagged with 
    `project_has_dob_multi`. Created in [review_dob.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/review_dob.sql).
* **`review_dob`:** This is the same as `_review_dob`, with the array values transformed to strings for export.
* **`corrections_applied`:** Contains all successfully-applied corrections from `corrections_main`
* **`corrections_not_applied`:** Contains corrections from `corrections_main` that could not get applied, either because the field wasn't valid or the old_value did not match any existing records.

## Corrections tables
These are downloaded from the private repo [db-knownprojects-data](https://github.com/NYCPlanning/db-knownprojects-data)
* **`corrections_zap`:** Corrections table for adding and removing ZAP records from KPDB. This gets downloaded from the For more information, see the [ZAP review instructions](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---ZAP-project-add-removal).
* **`corrections_main`:** Corrections table for modifying any value other than `units_net`. This table is intended for all corrections that do not rely on the relationships between records. For more information, see [main review instructions](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---Main-Process).
* **`corrections_project`:** Corrections table for modifying which records refer to the same project. The default is to assume that spatially overlapping records refer to the same project. For more information, see the [project review instructions](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---Non-DOB-Records-to-Each-Other).
* **`corrections_dob`:** Corrections table either adding or removing matches between DOB and non-DOB records. This table is necessary because a DOB record cannot be associated with more than one project. For more information, see the [DOB review instructions](https://github.com/NYCPlanning/db-knownprojects/wiki/Corrections---Project-to-DOB-Matching).

## Output tables
* **`kpdb`:** Final output of KPDB, created in [_export.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/_export.sql). Only difference from `_kpdb` is which fields are included.

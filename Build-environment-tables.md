# Description of tables in the knownprojects build environment

## Source tables
There are two types of source tables. Those without a `_proj` suffix are raw source data, as imported from recipes. Those with the `_proj` suffix are "project-level tables." This means that they have been converted to a shared schema, have normalized date fields, have geometries merged from mappluto where necessary, and have on row per project per source (i.e. sources that list one row per BBL have these rows "rolled up" into a single record).

DCP application data requires a lot more pre-processing than the other sources. See the ZAP table section below.

* **`dcp_application`:**
* **`dcp_housing`:** A copy of the [housing database](https://github.com/NYCPlanning/db-developments)
* **`dcp_housing_poly`:** Housing database with formatted dates, BBL geometries, and shared schema. Created in [dcp_housing.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/dcp_housing.sql)
* **`dcp_knownprojects`:** KPDB from previous release
* **`dcp_n_study`:** Neighborhood study rezoning commitment input data
* **`dcp_n_study_future`:** Input data for future neighborhood studies
* **`dcp_n_study_projected`:** Input data for Neighborhood Study Projected Development Sites
* **`dcp_planneradded`:** Contains projects manually identified by planners in pre-2020 versions of KPDB.
* **`edc_projects`:** EDC projected projects source data
* **`esd_projects`:** Empire State Developments projected projects source data
* **`hpd_pc`:** HPD projected closings source data
* **`hpd_rfp`:** HPD Requests For Proposals source data. Has one record per BBL.

## ZAP tables
+ **`dcp_projects`:**
+ **`dcp_projectactions`:**
+ **`dcp_projectbbls`:**

## Manual review tables

## Intermediate tables
* **`combined`:** A combination of all project-level tables (those with the "_proj" suffix), excluding DOB records. This is the table that gets updated with the correct `sub_cluster_id` after the first round of manual review. Created in [combine.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/combine.sql)

## Output tables
* **`kpdb.{VERSION}`:** This is version of KPDB that gets sent for final manual review. To create this table:
     1. Table gets created in [resolve_clusters.py](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/python/resolve_clusters.py), where `kpdb_gross.{VERSION}` undergoes unit deduplication.
     2. Records from `dcp_n_study_future_proj` and `dcp_n_study_projected_proj` get appended in [add_remaining_n_study.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/add_remaining_n_study.sql).
     3. Phasing mapping from status fields and dates occurs in [phasing.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/phasing.sql) and [phasing_counts.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/phasing_counts.sql).
     4. Status phrases get normalized in [normalize_status.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/normalize_status.sql).
     5. Boolean flags get populated in [assign_boolean.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/assign_boolean.sql).

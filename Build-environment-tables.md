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

## Review tables
* **`combined`:** A combination of all project-level tables, excluding DOB records.
* **`review_project`:** 
* **`review_dob`:** 

## Output tables
* **`kpdb`:** Final output of KPDB 

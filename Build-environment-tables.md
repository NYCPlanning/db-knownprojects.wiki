# Description of tables in the knownprojects build environment

## Source tables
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

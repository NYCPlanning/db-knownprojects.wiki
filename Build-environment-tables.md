# Description of tables in the knownprojects build environment

## Source tables
+ **`dcp_projects`:**
+ **`dcp_projectactions`:**
+ **`dcp_projectbbls`:**
* **`dcp_housing`:** A copy of the [housing database](https://github.com/NYCPlanning/db-developments)
* **`dcp_knownprojects`:** KPDB from previous release
* **`dcp_n_study`:** Neighborhood study rezoning commitment input data
* **`dcp_n_study_future`:** Input data for future neighborhood studies
* **`dcp_n_study_projected`:** Input data for Neighborhood Study Projected Development Sites
* **`dcp_planneradded`:** Contains projects manually identified by planners in pre-2020 versions of KPDB.
* **`edc_projects`:** EDC projected projects source data
* **`esd_projects`:** Empire State Developments projected projects source data
* **`hpd_pc`:** HPD projected closings source data
* **`hpd_rfp`:** HPD Requests For Proposals source data. Has one record per BBL.

## Intermediate tables
* **`dcp_application`:**
* **`dcp_housing_poly`:** Housing database with formatted dates, BBL geometries, phasing, and boolean flags. Created in [dcp_housing.sql](https://github.com/NYCPlanning/db-knownprojects/blob/dev/knownprojects_build/sql/dcp_housing.sql).
   - Excludes demolitions and withdrawn jobs.
   - For class A, exludes jobs with no residential unit change, 
alterations removing units, and jobs where the proposed 
residential units are 0.
   - For class B, and record with positive initial or proposed
units are included. These records only provide context for DOB
match review, and get excluded from the final KPDB output.
   - Polygon geometries come from a join with mappluto on BBL, primarily, and a spatial join secondarily.

* **`combined`:** A combination of all project-level tables

## Review tables
* **`review_project`:** 
* **`review_dob`:** 

## Output tables
* **`kpdb`:** Final output of KPDB 

# Description of tables in the knownprojects build environment

## Source tables
There are two types of source tables. Those without a `_proj` suffix are raw source data, as imported from recipes. Those with the `_proj` suffix are "project-level tables." This means that they have been converted to a shared schema, have normalized date fields, have geometries merged from mappluto where necessary, and have on row per project per source (i.e. sources that list one row per BBL have these rows "rolled up" into a single record).

DCP application data requires a lot more pre-processing than the other sources. See the ZAP table section below.

* **`dcp_application`:**
* **`dcp_application_proj`:**
* **`dcp_housing`:** A copy of devDB
* **`dcp_housing_proj`:** devDB with formatted dates, BBL geometries, and shared schema
* **`dcp_knownprojects`:**
* **`dcp_n_study`:** Neighborhood study rezoning commitment input data
* **`dcp_n_study_proj`:** Neighborhood study data rolled up to the level of a commitment site. Geometries are the union of BBL geometries in dcp_n_study. The record_id is a hash, and the record_name contains both the neighborhood study and the commitment site. In shared schema.
* **`dcp_n_study_future`:** Input data for future neighborhood studies
* **`dcp_n_study_future_proj`:** Version of dcp_n_study_future in shared schema. The record_id is a hash and the record_name specifies the future rezoning development. Geometry from dcp_n_study_future.
* **`dcp_n_study_projected`:** Input data for Neighborhood Study Projected Development Sites
* **`dcp_n_study_projected_proj`:** Version of dcp_n_study_projected in the shared schema. Effective date is normalized. Geometries come from dcp_n_study_projected.
* **`dcp_planneradded`:** Contains projects manually identified by planners in pre-2020 versions of KPDB.
* **`dcp_planneradded_proj`:** Version of dcp_planneradded in shared schema
* **`edc_projects`:**
* **`edc_projects_proj`:**
* **`esd_projects`:**
* **`esd_projects_proj`:**
* **`hpd_pc`:**
* **`hpd_pc_proj`:**
* **`hpd_rfp`:**
* **`hpd_rfp_proj`:**

## ZAP tables
+ dcp_project
+ dcp_projectaction
+ dcp_projectbbl
+ project_geoms

## Manual review tables
* clusters.{VERSION}:
* dob_review:
* kpdb_corrections:
* reviewed_clusters.{VERSION}
* reviewed_dob_match.{VERSION}

## Intermediate tables
* combined:
* combined_dob:
* kpdb_gross.{VERSION}:
* combined.{VERSION}:

## Output tables
* kpdb.{VERSION}:

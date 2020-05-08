# Description of tables in the knownprojects build environment

## Source tables
There are two types of source tables. Those without a `_proj` suffix are raw source data, as imported from recipes. Those with the `_proj` suffix are "project-level tables." This means that they have been converted to a shared schema, have normalized date fields, have geometries merged from mappluto where necessary, and have on row per project per source (i.e. sources that list one row per BBL have these rows "rolled up" into a single record).

DCP application data requires a lot more pre-processing than the other sources. See the ZAP table section below.

* dcp_application:
* dcp_application_proj:
* dcp_housing:
* dcp_housing_proj:
* dcp_knownprojects:
* dcp_n_study:
* dcp_n_study_proj:
* dcp_n_study_future:
* dcp_n_study_future_proj:
* dcp_n_study_projected:
* dcp_n_study_projected_proj:
* dcp_planneradded:
* dcp_planneradded_proj:
* edc_projects:
* edc_projects_proj:
* esd_projects:
* esd_projects_proj:
* hpd_pc:
* hpd_pc_proj:
* hpd_rfp:
* hpd_rfp_proj:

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

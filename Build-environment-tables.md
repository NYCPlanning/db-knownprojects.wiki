# Description of tables in the knownprojects build environment

## Source tables
There are two types of source tables. Those without a `_proj` suffix are raw source data, as imported from recipes. Those with the `_proj` suffix are "project-level tables." This means that they have been converted to a shared schema, have normalized date fields, have geometries merged from mappluto where necessary, and have on row per project per source (i.e. sources that list one row per BBL have these rows "rolled up" into a single record).

DCP application data requires a lot more pre-processing than the other sources. See the ZAP table section below.

* **`dcp_application`:**
* **`dcp_application_proj`:**
* **`dcp_housing`:** A copy of the [housing database](https://github.com/NYCPlanning/db-developments)
* **`dcp_housing_proj`:** Housing database with formatted dates, BBL geometries, and shared schema. Created in [dcp_housing.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/dcp_housing.sql)
* **`dcp_knownprojects`:**
* **`dcp_n_study`:** Neighborhood study rezoning commitment input data
* **`dcp_n_study_proj`:** Neighborhood study data rolled up to the level of a commitment site. Geometries are the union of BBL geometries in `dcp_n_study`. The `record_id` is a hash, and the `record_name` contains both the neighborhood study and the commitment site. In shared schema. Created in [dcp_n_study.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/dcp_n_study.sql).
* **`dcp_n_study_future`:** Input data for future neighborhood studies
* **`dcp_n_study_future_proj`:** Version of `dcp_n_study_future` in shared schema. The `record_id` is a hash and the `record_name` specifies the future rezoning development. Geometry from `dcp_n_study_future`. Created in [dcp_n_study_future.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/dcp_n_study_future.sql).
* **`dcp_n_study_projected`:** Input data for Neighborhood Study Projected Development Sites
* **`dcp_n_study_projected_proj`:** Version of `dcp_n_study_projected` in the shared schema. Effective date is normalized. Geometries come from `dcp_n_study_projected`. Created in [dcp_n_study_projected.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/dcp_n_study_projected.sql).
* **`dcp_planneradded`:** Contains projects manually identified by planners in pre-2020 versions of KPDB.
* **`dcp_planneradded_proj`:** Version of `dcp_planneradded` in shared schema. Created in [dcp_planneradded.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/dcp_planneradded.sql).
* **`edc_projects`:** EDC projected projects source data
* **`edc_projects_proj`:** A version of `edc_projects` in the shared schema. The `record_id` contains a hash. The `record_name` is what the source table describes as the project name. Geometries come from merge with mappluto. Created in [edc_projects.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/edc_projects.sql).
* **`esd_projects`:** Empire State Developments projected projects source data
* **`esd_projects_proj`:** Version of `esd_projects` in shared schema. The records in `esd_projects` are rolled up into a single record per ESD project. Geometries come from mappluto merge and are also rolled up. The `record_id` contains a hash and the `record_name` is the ESD project name. Created in [esd_projects.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/esd_projects.sql).
* **`hpd_pc`:** HPD projected closings source data
* **`hpd_pc_proj`:** Version of `hpd_pc` in shared schema. Geometries come from merge with mappluto. There is a single record per building + project. The `record_id` contains the HPD project ID followed by a slash and then the HPD building ID. The `units_gross` field contains the mean of the minimum and maximum projected units in the source table. Created in [hpd_pc.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/hpd_pc.sql).
* **`hpd_rfp`:** HPD Requests For Proposals source data. Has one record per BBL.
* **`hpd_rfp_proj`:** Version of `hpd_rfp_proj` in the shared schema. Geometries come from a merge with mappluto. The BBL-level rows in the source table get rolled into one row per request for proposals. The closing date is normalized. The `record_id` contains a hash, and the `record_name` contains the name of the request for proposals. Created in [hpd_rfp.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/hpd_rfp.sql]).

## ZAP tables
+ **`dcp_project`:**
+ **`dcp_projectaction`:**
+ **`dcp_projectbbl`:**
+ **`project_geoms`:**

## Manual review tables
* **`clusters.{VERSION}`:** Contains records from all project-level tables except for `dcp_housing_proj`, `dcp_n_study_future_proj`, and `dcp_n_study_projected_proj`, where the record from one source spatially overlaps with a record from another source. The set of all spatially overlapping clusters gets assigned a `cluster_id`. The `sub_cluster_id` comes from the first manual review stage. It is initially 1, but gets overwritten by data in the `reviewed_clusters.{VERSION}` table. There are more clusters in this table than in `reviewed_clusters.{VERSION}`. This is because we do not output clusters for review where the `units_gross` match exactly. The assumption is that these refer to the same project, and so do not need review. This table gets downloaded from carto, along with the results from reviewing "clusters_unresolved_{VERSION}". This is loaded to the build environment from carto in [carto_to_build.py](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/python/carto_to_build.py). The original "clusters_{VERSION}" on carto is created in [clusters.py](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/python/clusters.py).
* **`dob_review`:** Contains the spatial and temporal matches between records from `dcp_housing_proj` and `combined`. Any time a DOB record matches with a record that is in a cluster, the entire cluster gets put into `dob_review` so that reviewers have context. Created in [dob_match.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/dob_match.sql). This table gets uploaded to carto  as "dob_review_{VERSION}" for review in [upload_dob_match_to_carto.py](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/python/upload_dob_match_to_carto.py)
* **`kpdb_corrections`:**
* **`reviewed_clusters.{VERSION}`:** This contains the results of the first manual review phase. It is downloaded from carto. The review table on carto is called "clusters_unresolved_{VERSION}". The difference between this table and "clusters_{VERSION}" is that it does not contain clusters where `gross_units` is the same for every row. This is loaded to the build environment from carto in [carto_to_build.py](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/python/carto_to_build.py). The original "clusters_unresolved_{VERSION}" is created in [clusters.py](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/python/clusters.py).
* **`reviewed_dob_match.{VERSION}`:** This contains the results of the second manual review phase. After reviewers complete reviews of "dob_review_{VERSION}" on carto, the results get loaded back into the build environment in [dob_review_to_build.py](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/python/dob_review_to_build.py).

## Intermediate tables
* **`combined`:** A combination of all project-level tables (those with the "_proj" suffix), excluding DOB records. This is the table that gets updated with the correct `sub_cluster_id` after the first round of manual review. Created in [combine.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/combine.sql)
* **`kpdb_gross.{VERSION}`:** This is a combination of `combined`, described above, and `dcp_housing_proj`. Records that come from `dcp_housing_proj` get updated `project_id`s from `reviewed_dob_match.{VERSION}`, unless the reviewers have indicated that the match was inaccurate. DOB-records that did not accurately match with a non-DOB record get stand-alone `project_id`s. Unlike `kpdb.{VERSION}`, this table has not yet gone through unit deduplication between sources. `kpdb_gross.{VERSION}` is created in [update_combined_dob.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/update_combined_dob.sql).
* **`combined.{VERSION}`:** Same as `combined`. Stores previous versions for back-ups.

## Output tables
* **`kpdb.{VERSION}`:** This is version of KPDB that gets sent for final manual review. To create this table:
     1. Table gets created in [resolve_clusters.py](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/python/resolve_clusters.py), where `kpdb_gross.{VERSION}` undergoes unit deduplication.
     2. Records from `dcp_n_study_future_proj` and `dcp_n_study_projected_proj` get appended in [add_remaining_n_study.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/add_remaining_n_study.sql).
     3. Phasing mapping from status fields and dates occurs in [phasing.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/phasing.sql) and [phasing_counts.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/phasing_counts.sql).
     4. Status phrases get normalized in [normalize_status.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/normalize_status.sql).
     5. Boolean flags get populated in [assign_boolean.sql](https://github.com/NYCPlanning/db-knownprojects/blob/master/knownprojects_build/sql/assign_boolean.sql).

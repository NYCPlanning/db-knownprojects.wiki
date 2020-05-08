**NOTE:** In keeping with the request that `development_id` be replaced with `project_id` in the KPDB schema, these instructions will use the term "project" to refer to a cluster of records that really refer to the same "known project." For example if you verify that all records with `cluster_id` of 14 are related (and thus should have units deduped between records), *all* of these records make up a "project."

***

## Overview

KPDB is a compilation of development data from a variety of sources. Frequently, multiple sources will capture information, including unit counts, of the same project. In order to not double-count units, we need to know which records are duplicating information. The purpose of the cluster review process is to verify which spatially overlapping records are referring to the same project. We assume that records are distinct *within* each input table. This review is to compare records *between* sources.

For your review, we generate a table that contains all projects that spatially overlap with each other. We have removed overlapping records that have the same unit count. The assumption is that these matches are accurate, and so don't need manual review.

Each group of overlapping records is assigned a `cluster_id`. Each record also gets a `sub_cluster_id`, which initially contains all ones.

## Workflow outline

Please go through the table titled clusters_unresolved_{VERSION}, editing one cluster at a time. For each group of records that shares a `cluster_id`:

1. If all records refer to the same project, keep these records as-is and move on to the next cluster
2. If the cluster's records refer to two or more projects, edit the `sub_cluster_id` fields so that each distinct project within this cluster gets a different number. For simplicity, use integers counting up from one.

Once you've reviewed all clusters in the table, you are done!

Please notify Data Engineering before and after editing this table in Carto.

# Workflow:
![workflow](https://user-images.githubusercontent.com/13207770/79246248-2662ac00-7e47-11ea-961a-8778f0317b56.png)

1. Data Engineering puts all source-data tables into Postgis, extracting relevant columns. Some normalization happens here. This includes: getting dates into a consistent format, generating unique record IDs where they don't yet exist, and the direct mapping of columns in the source data to the KPDB schema. There is also a lot of preprocessing of ZAP records in this step, such as combining dates from original applications with the most recent unit-count data from renewals. This normalization lets us combine the different source data tables into one giant table.

2. Using the compiled source data, we then figure out where different records overlap by performing spatial joins.  The purpose of this step is to identify records that contain information about the same project. This step finds overlaps between records from different sources, and does not include DOB records. We do not identify overlaps between records from the same source. The assumption is that records from the same source are distinct. We use these overlaps to create a cluster table for review.

3. The next step is a **manual review step**. In this step, HED or CP will go through each cluster identified in step 2, and verify whether these records refer to the same project. Please see the [instructions for the cluster review process.](https://github.com/NYCPlanning/db-knownprojects/wiki/Cluster-review-process) for more detail.

4. Data Engineering with read the completed review table back into our build environment and update records with the verified project IDs. Stand-alone records get their own project IDs. We then use another round of spatial and temporal joins to find matches between DOB records and non-DOB records (or verified clusters of non-DOB records). We create a table containing all matches for the next round of review.

5. Next is the second **manual review step**. In this step, HED or CP will verify whether the matches we found between DOB records and non-DOB records (or clusters of records) actually refer to the same project. Please see the [instructions for the DOB match review process.](https://github.com/NYCPlanning/db-knownprojects/wiki/DOB-review-process) for more detail.

6. Once we have the completed DOB review table, Data Engineering reads the results back into our build environment. We update our working KPDB table to account for DOB matches. Once we know how all of the source tables relate to each other, we then use a hierarchy to automatically subtract duplicate unit counts from the records within each project (creating `units_net`). This step is also where we apply phasing assumptions. Finally, we put the table into the final schema.

7. Once we have a comprehensive output, HED or CP performs the final **manual review step**. There are multiple aspects to this review. These include: soliciting planner input, making corrections to specific attributes for existing KPDB records, adding and excluding KPDB records, and correcting geometries. For more information about the manual research and edits, please see [the instructions for the manual corrections process](https://github.com/NYCPlanning/db-knownprojects/wiki/KPDB-corrections-process:-in-depth-research).

8. Finally, Data Engineering incorporates the planner-added project table, changes records based on the corrections file, and updates geometries where necessary. Once all of these edits incorporated, they produce the final KPDB by re-running the automated unit deduplication.

# Resolve Cluster: 
![cluster](https://user-images.githubusercontent.com/13207770/79247804-f916fd80-7e48-11ea-90a9-eff3f81f631b.png)
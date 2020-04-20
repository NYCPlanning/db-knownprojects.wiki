## Correction table schema:
project id | field | old value | new value | editor | date | Project Name | Notes
-- | -- | -- | -- | -- | -- | -- | --
Unique ID of the project | Field where the value needs to be updated | Value that needs to be changed | New value | Name of person who made the edit | Date the edit was made |   |  

## Types of Corrections:


Correction/Update Type | Means to correct | Next steps
-- | -- | --
Updating project information in non-planner added sources | Corrections table | none
Confirming project clustering for geographically overlapping projects | Cluster Table 1 + 2; may need another review type for DOB overlaps with records in other sources that are not otherwise parts of "clusters" | Confirm; Include planner inputs from last year in Round 1; EDM to provide recommendation on DOB overlaps for "non-clusters"
Adding project clustering for projects with IDs not caught in Cluster Tables | Corrections table in (tentatively) Round 3 of review | none
Excluding project overlaps for projects with IDs not caught in Cluster Tables | Corrections table in (tentatively) Round 3 of review | none
Adding project overlaps for projects without IDs (new planner added projects)  not caught in Cluster Tables | Planner-added projects table using cluster/subcluster fields | none
Excluding project overlaps for projects without IDs (new planner added projects) not caught in Cluster Tables | Should not happen through improved planner-added projects process | none
Editing geometry of project not at the source.      Correcting project BBL. Possible change types:   - remove BBL (simple removal or due to transfer of dev rights)   - add BBL   - merge BBLs into new lot   - subdivide BBL into new lots   - BBL ID change/alias (most often with condo lots) | To be determined | To be prompted to discuss by EDM
Including projects from DOB/ZAP which were excluded in initial processing | For Zap- have planners update Zap; for DOB add a "planner added project" | none
Excluding project which was included in initial processing | Corrections table | none
Updating previous year's planner-added projects | Planner-added projects | none
Adding new planner-added projects | Planner added projects | none
Omiting planner-added projects (previous years and this year) | Planner-added projects table (add new "Omit" boolean and "Reason for Omissions" with validated inputs) | none
Planner review of Zap unit count | Corrections table, using as reference KPDB prelim output with added fields "ZAP unit count" and "ZAP unit count source" in addition to KPDB unit count that represents corrected units | EDM to discuss process with HED to ensure similarity with Housing DB process currently being developed, then to be revisited.
Planner review of Zap projects more broadly (e.g. phasing) | To be discussed | Discuss - how to flag projects that need review? Do they need to review anything besides ZAP? Need to have longer discussion about phasing
CP/HED corrections or changes to planner inputs | Planner-added projects table for planner-added projects | none


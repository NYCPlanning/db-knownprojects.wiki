1) If a cluster does not have the **needs_review** flag (needs_review is 0), we simply want you to verify that the DOB matches are accurate. If things look good, we do not need you to change anything before we can move on to counting units.
* If the DOB job is in the correct cluster, leave it as is
* If the DOB job should not be in the cluster, nor in any nearby clusters, change the **incorrect_match** value from 0 to 1
* If the DOB job should not be in the cluster, and instead should be in a different cluster, update the DOB record's **development_id**.  The development_id is a concatenation of the cluster and subcluster values.
2) Clusters that do have a needs_review flag (needs_review is 1) must be reviewed before we can do any automated unit counting. These clusters contain at least one DOB record with a **dob_multimatch** flag. This means that the DOB job overlapped with more than one cluster, and we need you to tell us which of these clusters (if any) it actually relates to.
* For the accurate cluster, leave incorrect_match as 0
* For the inaccurate cluster match, change the incorrect_match to 1
* If none of the cluster matches are accurate for this DOB job, then change all incorrect_match to 0

How do you know you're done with your review?
* Check that every DOB job with a dob_multimatch flag has no more than one record with a 0 incorrect_match
* You've looked at all clusters with needs_review, and all of the DOB records in those clusters have an accurate development_id and incorrect_match value
# zap_record_ids

The new workflow deprecated the existing method of adding and removing with `corrections_zap` table. Instead, giving the research team more control over the ZAP projects included in KPDB. `zap_record_ids` list is the exhaustive list for records included meaning any records not on the list would get dropped after the filtering logics are applied to it. Also based on current logics, any records dropped by the filtering logics would get added back if they are part of this list. 

## How to add to the list?
Housing team should receive a list of new ZAP projects added since the last KPDB update. This is currently done manually but could be automated. The filtering is based on the `createdon` date and should look back to a year normally since the last build. For example, if the 2021 version KPDB is built in November of 2021 and new build is happening in November of 2022 then the new records between November 2021 and November 2022 should be provided to Housing. 

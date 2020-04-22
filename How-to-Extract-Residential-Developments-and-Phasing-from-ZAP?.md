# Current Approach: 
https://github.com/NYCPlanning/db-knownprojects/wiki/ZAP-Filter

# Potential Approach: 
based on what we see in the database, there are two main tables that we could be using: 
1. `dcp_projects`
date fields: 
```
dcp_cemplannedcompletiondate
dcp_certificationtargetdate
dcp_cmplannedcompletiondate
dcp_dcptargetcertificationdate
dcp_isplannedpostcertenddateoverridden
dcp_isplannedpostcertenddateoverriddenname
dcp_ispostcertstartdateoverridden
dcp_ispostcertstartdateoverriddenname
dcp_isprecertstartdateoverridden
dcp_isprecertstartdateoverriddenname
dcp_istargetcertificationdateoverridden
dcp_istargetcertificationdateoverriddenname
dcp_lastmilestonedate
dcp_migratedceqrlastupdateddate
dcp_migratedlastupdateddate
dcp_plannedpostcertenddate
dcp_postcertstartdate
dcp_precertstartdate
dcp_projectstagedate
dcp_projectstatusdate
dcp_statusdate
dcp_targetcertenddate
dcp_daysonhold_date
dcp_validatedcommunitydistricts
dcp_cpcdeadlinedate
dcp_totalprecertonholddays_date
dcp_publicvisibilitydate
dcp_ulurpearliestpossiblecertificationdate
```
units field: 
```
dcp_numberofnewdwellingunits
dcp_totalnoofdusinprojecd
dcp_mihdushighernumber
dcp_mihduslowernumber
dcp_noofvoluntaryaffordabledus
```
descriptive fields: 
```
dcp_projectdescription
dcp_projectbrief
dcp_projectname
dcp_projecttype
dcp_projecttypename
```
status fields:
```
dcp_currentprojectstatustrack
dcp_publicstatus
dcp_publicstatusname
dcp_cpcdeadlinestatus
dcp_currentprojectstatustrackname
dcp_currentstatuscounter
statuscode
statecode
```
2. `dcp_actions`
descriptive fields: 
```
dcp_name
dcp_action (in hash, need a lookup)
dcp_action
dcp_actionhierarchy
dcp_comment
dcp_prefix
```
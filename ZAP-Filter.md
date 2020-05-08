## General Rules About the Filters: 
After filtering, each record in the ZAP extract should satisfy the following: 
1. satisfy the year filter: 
   + has `dcp_projectcompleted` or `dcp_certifiedreferred` at/after 2010
   + or has both `dcp_projectcompleted` and `dcp_certifiedreferred` as NULL
2. is considered as residential:
   + either have residential unit count related fields filled (non-NULL)
   + or have text matched with provided patterns in `6`
3. is not a school seat certification 
4. doesn't have status code as on of the following:
   + Record Closed
   + Terminated
   + Withdrawn
5. doesn't have applicant type as DCP
6. all projects marked as `remove` in the corrections table are removed, and all projects marked as `add` in the corrections table are added, regardless of above rules

## Detailed Filters
For the purpose of Known Projects Database, we have the following filters:
1. We __include__ records that have either `dcp_projectcompleted` or `dcp_certifiedreferred` at/after 2010, or have both  `dcp_projectcompleted` and `dcp_certifiedreferred` as NULL (which indicates a project is very new)
```sql
year_filter as (
	SELECT dcp_name
	FROM dcp_project
	WHERE (extract(year FROM dcp_projectcompleted) >= 2010
	or extract(year FROM dcp_certifiedreferred) >= 2010
	or (dcp_projectcompleted is NULL and dcp_certifiedreferred is NULL))),
```
2. We __include__ records that have `statuscode` other than `Record Closed`, `Terminated`, `Withdrawn`
```sql 
-- note the followinf filter is used for exclusion not inclusion
status_filter as (
	SELECT dcp_name
	FROM dcp_project
	WHERE statuscode ~* 'Record Closed|Terminated|Withdrawn'),
```
3. We __include__ a record if a record has non-NULL and non-zero value in on of the following fields: `[dcp_numberofnewdwellingunits,dcp_totalnoofdusinprojecd,dcp_mihdushighernumber,dcp_mihduslowernumber,dcp_noofvoluntaryaffordabledus,dcp_residentialsqft]`, then it is considered as a residential project
```sql
resid_units_filter as (
	SELECT dcp_name
	FROM dcp_project
	WHERE dcp_residentialsqft > 0
	or dcp_totalnoofdusinprojecd > 0
	or dcp_mihdushighernumber > 0
	or dcp_mihduslowernumber > 0
	or dcp_numberofnewdwellingunits > 0
	or dcp_noofvoluntaryaffordabledus >0),
```
4. We __exclude__ school seat certifications projects. School seat certifications related projects are identified by the following filter: 
```sql
school_seat_filter as (
	SELECT dcp_name
	FROM dcp_project
	WHERE dcp_sischoolseat is TRUE
	or dcp_projectbrief||dcp_projectdescription||dcp_projectname like 'SS%'
	or dcp_projectbrief||dcp_projectdescription||dcp_projectname ~* 'school seat|schools seat'
),
```
5. we __exclude__ any projects that have `DCP` as applicant type
```sql
applicant_filter as (
	SELECT dcp_name
	FROM dcp_project
	WHERE dcp_applicanttype = 'DCP'),
```
6. We __include__ any projects that could be residential according to the following text pattern matching filter: 
```sql
text_filter as (
	SELECT dcp_name
	FROM dcp_project
	WHERE 
        -- must include the following: 
        regexp_replace(
			dcp_projectbrief||dcp_projectdescription||dcp_projectname, 
			'[^a-zA-Z0-9]+', ' ','g') ~* 
		array_to_string(ARRAY[
		'home','family','resid',
		'appartment','apt','affordable',
		'living', 'housi', 'mih','DUs'], '|')
        -- must exclude the following: 
	AND regexp_replace(
			dcp_projectbrief||dcp_projectdescription||dcp_projectname, 
			'[^a-zA-Z0-9]+', ' ','g') !~* 
		array_to_string(ARRAY[
		'RESIDENTIAL TO COMMERCIAL', 
		'SINGLE-FAMILY', 'SINGLE FAMILY', 
		'1-FAMILY', 'ONE FAMILY', 
		'ONE-FAMILY', '1 FAMILY',
		'FLOATING', 'TRANSITIONAL', 'FOSTER', 
		'ILLUMIN', 'RESIDENCE DISTRICT', 
		'LANDMARKS PRESERVATION COMMISSION',
		'EXISTING HOME', 'EXISTING HOUSE', 
		'NUMBER OF BEDS', 'EATING AND DRINKING', 
		'NO INCREASE', 'ENLARGEMENT', 'NON-RESIDENTIAL', 
		'LIVINGSTON', 'AMBULATORY', 
		'APPLICATION FOR PARKING',
		'CHAIRPERSON CERTIFICATION',
		'ROOFTOP'], '|')),
```

## About `number_of_units`: 
### The `number_of_units` field is picked based on the following priority: 
1. `dcp_numberofnewdwellingunits `: New_Dwelling_Units (This field may be omitted in future KPDB-runs as it becomes out of date)
2. `dcp_totalnoofdusinprojecd` : Total_Dwelling_Units_In_Project
3. `dcp_mihdushighernumber+dcp_noofvoluntaryaffordabledus`: MIH_Higher + voluntary_affordable_dwelling_units_non_mih (HED working to get the MIH_Higher filled in for all records)
4. `dcp_mihduslowernumber+dcp_noofvoluntaryaffordabledus`: MIH_Lower + voluntary_affordable_dwelling_units_non_mih

### Rules: 
We take whichever the 4 bullet points above that's not null in above mentioned order as `number_of_units`
```sql
COALESCE(
		nullif(dcp_numberofnewdwellingunits,0),
		nullif(dcp_totalnoofdusinprojecd,0),
		nullif(dcp_mihdushighernumber+ 
			dcp_noofvoluntaryaffordabledus,0),
		nullif(dcp_mihduslowernumber+ 
			dcp_noofvoluntaryaffordabledus,0))
	as number_of_units,
```
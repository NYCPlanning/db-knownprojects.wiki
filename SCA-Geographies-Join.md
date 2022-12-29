## Carto

the current implementation to perform SCA join is with a series sql queries run on with [Carto Batch](https://cartodb.github.io/carto-batch-ui/). This would require both the username for CP Carto account and also an API key.

### credential and API key
the credential to logon to the CP division carto account is stored in the secrets file for DE.

Using that credential to logon to [the portal](https://nycplanning.carto.com/u/capitalplanning/your_apps) to get the API key to run batch jobs. 

## longform_csd_output, Longform_es_zone_output, and longform_subdist_output_cp_assumptions_2021 
Producing these three output are the next steps. The four ingredients required to run the sql queries are the final KPDB table, `nyc_school_districts`, `doe_schoolsubdistricts`, and `doe_school_zones_es`. Make sure those datasets are present on CP's Carto account and also they are updated to the latest versions.

Follow the documentation by Emily to produce the three csvs and qaqc these output by comparing them with previous versions using [jupyter notebook](https://nyco365.sharepoint.com/sites/NYCPLANNING/hed/Shared%20Documents/Forms/AllItems.aspx?csf=1&web=1&e=USwkjX&OR=Teams%2DHL&CT=1666123209848&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyOC8yMjA5MDQwMDcxMiIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&cid=352a8592%2Dc9f4%2D4e00%2D95a4%2Df2f40e9e39a7&FolderCTID=0x012000699434E58BB1024EB3FE3C0E62544267&id=%2Fsites%2FNYCPLANNING%2Fhed%2FShared%20Documents%2F01%20Projects%5Factive%2FHousing%20%28only%20current%20items%29%2FKPDB%2F2021%2FSCA%202021%2FQAQC&viewid=4e2d0d84%2D0e1a%2D460a%2Db248%2Da7f1048f5261). 

## 2021_Known_Projects_DB_SCAGeographies_vF_20220214  
the final deliverable to SCA is going to be created from the three tables from previous step. The way to generate this is with Excel formula and combined into a single xlsx file before sending to SCA. 

The spreadsheets used to perform the calculations for the previous years are in [this folder](https://nyco365.sharepoint.com/sites/NYCPLANNING/cp/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FNYCPLANNING%2Fcp%2FShared%20Documents%2F04%2E%20Knowledge%20Sharing%20and%20Data%2F99%2E%20Archive%2F03%2E%20Known%20Projects%20Database%2F03%2E%202021%20Update%2F04%5FSCA%20Allocations%2FOutput&p=true&ga=1). 

##READ ME for HED
this tab in Emily's KPDB OneNote contains the most detailed step-by-step to do that calculation to output the final ES zone and MS Zone allocation. 
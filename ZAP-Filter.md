
### For the purpose of Known Projects Database, we filter the records with the following criteria: 
1. Temporal filter: Only taking projects with completion date or certification date at or after **2012**

    ```sql
    (extract(year from dcp_projectcompleted) >= 2012 or extract(year from dcp_certifiedreferred) >= 2012
    ```

2. Project status filter: **NOT** taking projects that are **record closed**, **terminated** or **withdrawn**

    ```sql
    statuscode !~* 'Record Closed|Terminated|Withdrawn'
    ```
    
3. Applicant type filter: **NOT** taking projects with applicant type as **DCP**
    ```sql
    dcp_applicanttype != 'DCP'
    ```

4. Residential Flag Filter: 
    * text search that indicates project **could be** residential: 
        * home
        * family
        * resid
        * appartment
        * apt
        * affordable
        * dwell
        * living
        * housi
        * mih
        * DUs
    * but **NOT**:
        * RESIDENTIAL TO COMMERCIAL
        * SINGLE-FAMILY|SINGLE FAMILY
        * 1-FAMILY
        * ONE FAMILY
        * ONE-FAMILY
        * 1 FAMILY
        * FLOATING
        * TRANSITIONAL
        * FOSTER
        * ILLUMIN
        * RESIDENCE DISTRICT
        * LANDMARKS PRESERVATION COMMISSION
        * EXISTING HOME
        * EXISTING HOUSE
        * NUMBER OF BEDS
        * EATING AND DRINKING
        * NO INCREASE
        * ENLARGEMENT
        * NON-RESIDENTIAL
        * LIVINGSTON
        * AMBULATORY

    ```sql
    AND dcp_projectbrief||dcp_projectdescription||dcp_projectname ~*'home|family|resid|appartment|apt|affordable|dwell|living|housi|mih|DUs'
    AND dcp_projectbrief||dcp_projectdescription||dcp_projectname !~*'RESIDENTIAL TO COMMERCIAL|SINGLE-FAMILY|SINGLE FAMILY|1-FAMILY|ONE FAMILY|ONE-FAMILY|1 FAMILY'
    AND dcp_projectbrief||dcp_projectdescription||dcp_projectname !~*'FLOATING|TRANSITIONAL|FOSTER|ILLUMIN|RESIDENCE DISTRICT|LANDMARKS PRESERVATION COMMISSION'
    AND dcp_projectbrief||dcp_projectdescription||dcp_projectname !~*'EXISTING HOME|EXISTING HOUSE|NUMBER OF BEDS|EATING AND DRINKING|NO INCREASE|ENLARGEMENT|NON-RESIDENTIAL|LIVINGSTON|AMBULATORY'),
    ```
5. ~~Hard coded projects:~~
    * ~~**include**: P2005M0053, P2009M0294, P2014M0257~~
        ```sql
        dcp_name ~* 'P2005M0053|P2009M0294|P2014M0257'
        ```
    * ~~**exclude**: P2016Q0238, P2016R0149, P2012M0255~~
        ```sql
        dcp_name !~* 'P2016Q0238|P2016R0149|P2012M0255'
        ```

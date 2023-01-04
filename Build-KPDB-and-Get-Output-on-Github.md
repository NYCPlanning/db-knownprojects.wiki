You can build the KPDB without needing any softwares (or data) in your local environment by using the [Github Actions](https://github.com/NYCPlanning/db-knownprojects/actions) functionalities.

## the "Build" workflow
Once you are in the [Github Actions](https://github.com/NYCPlanning/db-knownprojects/actions) page for KPDB. Then navigates to the `Build` workflow using the panel to the left which should bring you to the view below. 
![Screenshot 2023-01-04 at 2 22 49 PM](https://user-images.githubusercontent.com/32075320/210633116-897fe006-ddd6-4c3b-b98c-b0082cd1d073.png)

Then use the dropdown menu to first choose the branch you want to run the production off. **Then also it asked you whether to use the latest datasets (defaulted to "no") which includes any source data updates and [manual corrections](https://github.com/NYCPlanning/db-knownprojects/wiki/Manual-Corrections-Ingestion) merged into `main` branch in the db-knownproject-data repo**. Then last option asked you whether to send the output to the (defaulted to "yes") and we will talk about how to access this in the next section. Click `Run workflow` to kick off a production run. 
![Screenshot 2023-01-04 at 2 24 29 PM](https://user-images.githubusercontent.com/32075320/210633402-c829e166-ccea-4a85-8d02-89dafb6051f9.png)

When a run is kicked off it would show up on the list of runs like below. You can click on the specific run to check on the status and details for each run. 

## Output in db-knownproject-data
Remember the db-knownproject-data is a private repo so you might need to request access for it. 

If the option for sent the output to db-knownproject-data was set to yes in the last step, then a new batch of output would be sent to the db-knownproject-data. The output would be timestamped by the date and also hour the production run finished. Click on the output branch name you want to access. 
![Screenshot 2023-01-04 at 2 47 41 PM](https://user-images.githubusercontent.com/32075320/210637017-542fabd1-3515-4d66-92ce-94caabf54e09.png)


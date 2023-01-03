## Create an issue
First navigate the KPDB data repo main page
![Screenshot 2023-01-03 at 10 53 50 AM](https://user-images.githubusercontent.com/32075320/210393079-bd44d834-09be-40fd-8436-8d99fbc2ccb3.png)

Then click on the issue tab to see this page. Then click the "New Issue"
![Screenshot 2023-01-03 at 11 09 13 AM](https://user-images.githubusercontent.com/32075320/210395659-26ad2b7e-1976-4de9-8ede-eb93ab767588.png)

Do not use the issue template instead use the "Open a blank issue" 
![Screenshot 2023-01-03 at 11 10 03 AM](https://user-images.githubusercontent.com/32075320/210395797-416469fc-ed10-418a-ba83-21fc22ce1903.png)


Give your issue an title and also some descriptions. Then click on "Submit new issue"
![Screenshot 2023-01-03 at 11 17 39 AM](https://user-images.githubusercontent.com/32075320/210397120-f4d6b550-c60c-43e1-9e69-9674e8be5a5a.png)

you should see an new issue got created immediately after. One key information here is the `#206` number which would be your issue number and also the number you should point the Pull Request to. 
![Screenshot 2023-01-03 at 11 18 52 AM](https://user-images.githubusercontent.com/32075320/210397323-baa31b16-4cc8-4571-b711-cd3d56a4354c.png)

## Create a Pull Request
Once you have your issue created and issue number. Go back to the [KPDB data repo home page](https://github.com/NYCPlanning/db-knownprojects-data). The home page should be automatically take you to the main branch which should be indicated right under the issue tab. It is automatic so it shouldn't require you to make a change but good to confirm. Then you can navigate to the `corrections` folder. 
![Screenshot 2023-01-03 at 11 24 57 AM](https://user-images.githubusercontent.com/32075320/210398331-649a8359-8b32-4f72-a1ab-6155055e2ad1.png)

Once you are inside the [corrections folder](https://github.com/NYCPlanning/db-knownprojects-data/tree/main/corrections), go to `Add file` dropdown and then choose the `Upload files` option. 
![Screenshot 2023-01-03 at 11 27 54 AM](https://user-images.githubusercontent.com/32075320/210398844-e190eb45-1eb5-41db-8354-4ca58a0048d6.png)

Once you choose your new corrections spreadsheet to be uploaded and **making sure the name is exactly the same as the file it is going to be replaced**. You can give it some commit messages. **Then select the option to Create a new branch for this commit and start a pull request.** We then highly recommend it to name the branch with the issue number (in this case `206`) included. This would help connect the issue and Pull Request which is addressing the issue. When everything looks good to create the Pull Request click on `Propose Changes` and it would take you to the final creation page for Pull Request. 
![Screenshot 2023-01-03 at 11 35 46 AM](https://user-images.githubusercontent.com/32075320/210400220-9cfc7e36-7c1e-4998-9e22-83143faac18d.png)

Before finalizing the Pull Request, use the `Reviewers` functionality on the right to tag appropriate EDM member to review the changes which could be viewed as you scroll to the lower bottom of this page. Once they were tagged then click on `Create Pull Request`. 
![Screenshot 2023-01-03 at 11 44 12 AM](https://user-images.githubusercontent.com/32075320/210401750-862fe6bf-077c-4ce8-854b-918c7aee813e.png)

Now you have a Pull Request created for the changes you want to make and EDM members should be notified by Github with the request to review. It should be noted at least for the early on of the process to not click on `Merge Pull Request` until at least one member of Data Engineering team approved the Pull Request. 
![Screenshot 2023-01-03 at 11 46 51 AM](https://user-images.githubusercontent.com/32075320/210402190-3e73064a-6ed0-437d-a9e6-67d2adbd3e5a.png)

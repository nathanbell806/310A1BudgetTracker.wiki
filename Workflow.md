Starting by forking this repo so that you have a copy you own.

The things we need the Main branch of our main repo(310A1BudgetTracker) to have
* Build.yml file has nathanbell806

<img width="978" alt="Screenshot 2023-08-17 at 12 49 06 AM" src="https://github.com/nathanbell806/310A1BudgetTracker/assets/100734619/2d855279-7d50-4ddd-8d32-6ecfda5c58b3">

* Pom.xml file has nathanbell806
<img width="462" alt="Screenshot 2023-08-17 at 12 55 23 AM" src="https://github.com/nathanbell806/310A1BudgetTracker/assets/100734619/44187741-051d-4f2c-98cf-b95e3d07e3e9">

In your repo the branch you want to check must have
* Build.yml file has [your github]
* Pom.xml file has [you github]

This means after updating your fork by pulling from the main repo(310A1BudgetTracker) you need to update both of these things in the branch you wish to do work. 

Now with your forked repo branch having your credentials and the main repo having its credentials, you can make the desired changes to the forked repos branch once you are satisfied with any changes and want to PR to the Main repo.

At this point ensure you have sonarcloud set up by going to sonarcloud.io and following the steps to add your project. Under github actions you can click maven, but nothing will happen until you make the PR. You do need to add your Sonar_token to your forked repo. But the rest just ensure your username is in the correct spots.

Then in order to run our first check on the quality of code in this branch, you should make a PR within your forked repo to another branch(which should be named appropriately, as this will be PRed into the main repo). 
<img width="1017" alt="Screenshot 2023-08-17 at 1 15 24 AM" src="https://github.com/nathanbell806/310A1BudgetTracker/assets/100734619/d288b787-9878-4ae4-b01d-549275d00352">


Your sonarcloud will complete the checks on the PR, which means we can accept these changes and move the code into the final branch on your forked repo.

Now simply though github, update this new branch to have the main repos credentials and submit a PR to the main repo. An easy way to update these after you have moved into your final forked branch is to use the edit feature on github. This is important as we don't want to push your personal credentials to the main repo. Your done. Someone can review your PR and merge. 
<img width="1183" alt="Screenshot 2023-08-17 at 12 59 58 AM" src="https://github.com/nathanbell806/310A1BudgetTracker/assets/100734619/d032f1fc-c0e7-472a-88f8-f270608f8fc0">



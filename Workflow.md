Starting by forking this repo so that you have a copy you own.

The things we need the Main branch of our main repo(310A1BudgetTracker) to have
* Build.yml file has nathanbell806

<img width="978" alt="Screenshot 2023-08-17 at 12 49 06 AM" src="https://github.com/nathanbell806/310A1BudgetTracker/assets/100734619/2d855279-7d50-4ddd-8d32-6ecfda5c58b3">

* Pom.xml file has nathanbell806
<img width="462" alt="Screenshot 2023-08-17 at 12 55 23 AM" src="https://github.com/nathanbell806/310A1BudgetTracker/assets/100734619/44187741-051d-4f2c-98cf-b95e3d07e3e9">

Your repo Main branch must have
* Build.yml file has [your github]
* Pom.xml file has [you github]

This means after updating your fork by pulling from the main repo(310A1BudgetTracker) you need to update both of these things. I suggest a simple commit from within GitHub changing the value of these two directly in your main branch. 
<img width="1183" alt="Screenshot 2023-08-17 at 12 59 58 AM" src="https://github.com/nathanbell806/310A1BudgetTracker/assets/100734619/d032f1fc-c0e7-472a-88f8-f270608f8fc0">

We can avoid having to update our main constantly by only updating the branch.

Now with your Main repo having your credentials and the main repo having its credentials, you can make the desired changes to the fork through a branch.

Then in order to run our first check on the quality of code in this branch, you should make a PR within your forked repo to another branch(which should be named appropriately, as this will be PRed into the main repo). Your sonarcloud will complete the checks on the PR which means we can accept these changes and move the code into the final branch.

Now simply though github update this new branch to have the main repos credentials and submit a PR to the main repo.


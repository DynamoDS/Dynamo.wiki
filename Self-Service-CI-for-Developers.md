## What is this?
Self-service CI is a CI system that enables developers/TD's to build and test their local branches before merging them into master. When a user submits a PR to his local branch, he can trigger this CI to ensure that his changes (1) do not break the build and (2) do not break any tests, before merging his code.

## How does it work?
The CI expects as input the following Git parameters: (1) repo URL and (2) branch name. When the user triggers a job, it then pulls the source for this branch, cleans and rebuilds the build, and runs all tests on NUnit. Once these steps are complete, an email is sent to the user with the results of the job. 

These emails basically have the same format as all other CI email reports - whether the build has failed, whether the tests have failed and if so, which tests have failed, or whether all have passed. They come with the following subject line:  
`<PASSED/FAILED> SelfService by user <ADS username> on branch:<branch name>`

## How do we use this?
1. Navigate to the Electric Commander page: https://ussclpdecmnd005.autodesk.com
2. Login with your ADS credentials

3. Under the `Projects` tab, navigate to `Dynamo` project
4. Search for the `Procedure` titled `DevCI_Self_Service_Dynamo` and open it
5. In the `DevCI_Self_Service_Dynamo` procedure page


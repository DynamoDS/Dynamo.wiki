# How to prepare for a new release
## New Major or minor Release
RC branch for major or minor release are usually based on master branch since there is usually API breaking changes in `master` or new features introduced. 

First step, make sure your local `master` branch is up-to-date, you can confirm by using `git status` or simply `git fetch origin` again. You should expect to see

```Json
git status
On branch master
Your branch is up to date with 'origin/master'.
Nothing to commit, working tree clean
```

Then Create a new branch based on current checked out branch.

* Use Github desktop UI or other clients which should be similar
* ![](https://user-images.githubusercontent.com/3942418/39888181-118db15a-5462-11e8-9021-5eff00f864e2.png)
* Name the new RC branch properly, e.g. Dynamo 3.0.0 release
* ![](https://user-images.githubusercontent.com/3942418/39889458-f03b3cbc-5465-11e8-99a9-ed6d337bf64d.png)
* Or use `git branch` command and set the base to be `master`, please refer to https://www.atlassian.com/git/tutorials/using-branches

Then cherry-pick bug fixes targeted for this branch and closing corresponding github issues or Jira tasks. please refer to https://www.previousnext.com.au/blog/intro-cherry-picking-git for using command `git cherry-pick`

Next step, bump up minor version in `master` so `master` branch is now distinguishable to the new RC branch.

Finally, you will need to upload nuget which are not built to `beta`. You can refer to https://github.com/DynamoDS/Dynamo/pull/8723 and https://github.com/DynamoDS/Dynamo/pull/8744 for how to upload official RC Nugets during release.

## Hotfix Release
RC branch for hotfix release is usually based on the previous RC branch, unless you are 100% sure there is neither API breaking changes in `master` nor new features introduced. In this case, make sure your local previous RC branch is up-to-date, you can confirm by using `git status` or simply `git fetch origin` again.

You should expect to see
```Json
git status
On branch RCX.X.X_master
Your branch is up to date with 'origin/RCX.X.X_master'.
Nothing to commit, working tree clean
```

Then Create a new branch based on current checked out branch. Then we should cherry-pick bug fixes targeted for this branch and closing corresponding github issues or Jira tasks.

* Use Github desktop UI or other clients which should be similar
* ![](https://user-images.githubusercontent.com/3942418/39888181-118db15a-5462-11e8-9021-5eff00f864e2.png)
* Name the new RC branch properly, e.g. Dynamo 2.0.2 hotfix release
* ![](https://user-images.githubusercontent.com/3942418/39889540-2dd3baf4-5466-11e8-882f-6c6917a50261.png)
* Or use `git branch` command and set the base to be `master`, please refer to https://www.atlassian.com/git/tutorials/using-branches

Then cherry-pick bug fixes targeted for this branch and closing corresponding github issues or Jira tasks. please refer to https://www.previousnext.com.au/blog/intro-cherry-picking-git for using command `git cherry-pick`

Next step, bump up build version in thew new RC branch so the new RC branch is now distinguishable to the old RC branch.

Finally, you will need to upload nuget which are not built to `beta`. You can refer to https://github.com/DynamoDS/Dynamo/pull/8723 and https://github.com/DynamoDS/Dynamo/pull/8744 for how to upload official RC Nugets during release. TODO: Add Jenkins documentation on how to upload Dynamo Nugets after build.

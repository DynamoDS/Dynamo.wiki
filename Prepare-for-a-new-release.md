# How to prepare for a new release
## New Major Release
RC branch for major release are usually based on master branch since there is usually API breaking changes in `master` or new features introduced. 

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
* ![](https://user-images.githubusercontent.com/3942418/39889269-6c5a5a7c-5465-11e8-87ac-50cfd60e0832.png)

* Or use `git branch` command and set the base to be `master`, please refer to https://www.atlassian.com/git/tutorials/using-branches

Then cherry-pick bug fixes targeted for this branch and closing corresponding github issues or Jira tasks. please refer to https://www.previousnext.com.au/blog/intro-cherry-picking-git for using command `git cherry-pick`

Next step, bump up minor version in `master` so `master` branch is now distinguishable to the new RC branch.

Finally, you will need to upload nuget which are not built to `beta`. You can refer to https://github.com/DynamoDS/Dynamo/pull/8723 and https://github.com/DynamoDS/Dynamo/pull/8744 for how to upload official RC Nugets during release.

## Hotfix Minor Release
RC branch for minor release are usually based on the previous RC branch, unless you are 100% sure there is nither API breaking changes in `master` nor new features introduced. In this case, make sure your local previous RC branch is up-to-date, you can confirm by using `git status` or simply `git fetch origin` again.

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

* ![](https://user-images.githubusercontent.com/3942418/39889196-2ffe51f0-5465-11e8-86c1-d73670df7f5b.png)

* Or use `git branch` command and set the base to be `master`, please refer to https://www.atlassian.com/git/tutorials/using-branches

Then cherry-pick bug fixes targeted for this branch and closing corresponding github issues or Jira tasks. please refer to https://www.previousnext.com.au/blog/intro-cherry-picking-git for using command `git cherry-pick`

Next step, bump up build version in thew new RC branch so the new RC branch is now distinguishable to the old RC branch.

Finally, you will need to upload nuget which are not built to `beta`. You can refer to https://github.com/DynamoDS/Dynamo/pull/8723 and https://github.com/DynamoDS/Dynamo/pull/8744 for how to upload official RC Nugets during release.

# How to create a new Release Candidate Branch
## New Major Release
RC branch for major release are usually based on master branch since there is usually API breaking changes in `master` or new features introduced. In this case, make sure your local `master` branch is up-to-date, you can confirm by using `git status` or simply `git fetch origin` again.

You should expect to see
```Json
git status
On branch master
Your branch is up to date with 'origin/master'.
Nothing to commit, working tree clean
```

Then Create a new branch based on current checked out branch. Then we should cherry-pick bug fixes targeted for this branch and closing corresponding github issues or Jira tasks.

Next step, bump up minor version in `master`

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

Next step, bump up build version in the newly created RC branch
# Your branch has diverged - git pull --rebase

After a `git fetch`, when `git status` shows
```
~/MOM6-examples$ git status
# On branch dev/master
# Your branch and 'origin/dev/master' have diverged,
# and have 3 and 2 different commit each, respectively.
```
then you have 3 commits to push but there are already 2 to "pull" which will stop you from being able to "push".

There are two ways forward. The first method results in merge-loops in the history. The second method often produces a linear-history (albeit with some commits in non-chronological order!).

## `git pull` (always create a merge)
If you issue `git pull` this will merge your 3 commits with the servers 2 commits and create a new commit. If there are no conflicts you will be prompted with a commit message
> Merge branch 'dev/master' of github.com:CommerceGov/NOAA-GFDL-MOM6-examples into dev/master

which you should leave unchanged and save. You can optionally add annotations for the merge (be sure to leave the second line blank).
Your next actions will depend on what a new `git status` reports. For example, it should say a [[Your branch is ahead - git push]].

If there are conflicts during the merge, you should resolve the conflicts and create commits following [[The commit procedure for MOM6 and MOM6-examples]].

## `git pull --rebase` (try to avoid a merge)
This method rewinds your own commits, advances through the commits from GitHub and then replays your commits after those from GitHub. Issue `git pull --rebase`, for example:
```
~/MOM6-examples$ git pull --rebase
First, rewinding head to replay your work on top of it...
Applying: Added new eddy parameterization
Applying: Fix problem with gnu compiler
```
If everything went well, your next actions will depend on what a new `git status` reports. For example, it should say a [[Your branch is ahead - git push]].

If a conflict occurs you will see
```
~/MOM6-examples$ git pull --rebase
First, rewinding head to replay your work on top of it...
Applying: Creating conflict
Using index info to reconstruct a base tree...
Falling back to patching base and 3-way merge...
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Failed to merge in the changes.
Patch failed at 0001 Creating conflict

When you have resolved this problem run "git rebase --continue".
If you would prefer to skip this patch, instead run "git rebase --skip".
To check out the original branch and stop rebasing run "git rebase --abort".
```
You will need to either resolve the conflicts or "abort" and try a merge as shown above.


For other workflow procedures see [[Setup and workflow for developers]].
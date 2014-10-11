# Your branch is behind and can be fast forwarded - git pull

After a `git fetch`, when `git status` shows:
```
# On branch dev/master
# Your branch is behind 'origin/dev/master' by 1 commit, and can be fast-forward
```
then you can "pull" in changes from GitHub without fear of [code] conflicts with your current working directory. Issue `git pull`, for example:
```
~/MOM6-examples$ git pull
Updating e7b8b46..fa7e377
Fast-forward
 README.md |    4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```
Your next actions will depend on what a new `git status` reports. For example, it might say a [[Sub-module has new commits]].

For other workflow procedures see [[Setup and workflow for developers]].

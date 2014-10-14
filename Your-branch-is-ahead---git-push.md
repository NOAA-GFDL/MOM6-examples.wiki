# Your branch is ahead - git push

After following [[The commit procedure for MOM6 and MOM6-examples]] a `git fetch` followed by a `git status` might show
> ```
> ~/MOM6-examples/src/MOM6$ git status
> # On branch dev/master
> # Your branch is ahead of 'origin/dev/master' by 1 commit.
> ```
If this is the case, then do a `git push`:
> ```
> % git push
> Counting objects: 5, done.
> Delta compression using up to 64 threads.
> Compressing objects: 100% (3/3), done.
> Writing objects: 100% (3/3), 432 bytes | 0 bytes/s, done.
> Total 3 (delta 1), reused 0 (delta 0)
> To git@gitlab.gfdl.noaa.gov:alistair.adcroft/mom6-workspace.git
>    ae8b847..6a38fe6  master -> master
> ```
Now everyone else can see the commits you have just pushed, either on GitHub or by using [[git status and fetch]].

For other workflow procedures see [[Workflow for developers]].
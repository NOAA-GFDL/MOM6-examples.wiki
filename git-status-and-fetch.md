# `git` status and fetch

`git status` is your friend. It tells you everything you should know. Because of the use of sub-modules `git status` might show statuses that are not covered in most `git` tutorials and documentation.

After a recent clone of MOM6-examples (see [[Installation of MOM6 and SIS2]]) a `git status` within the MOM6-examples directory will reveal
```
~/MOM6-examples$ git status
# On branch dev/master
nothing to commit (working directory clean)
```
which means everything is OK.

`git fetch` will check with the `origin`, in this case GitHub, and find out what has changed on the server since you last synced. `git fetch` __does not change your currently checked-out files__. It will do no harm.

If you see no messages after `git fetch` then you were already up to date. Often you will something like this:
```
~/MOM6-examples$ git fetch
Enter passphrase for key '/home/aja/.ssh/NOAA_rsa':
remote: Counting objects: 206, done.
remote: Compressing objects: 100% (121/121), done.
remote: Total 206 (delta 101), reused 116 (delta 83)
Receiving objects: 100% (206/206), 188.26 KiB | 0 bytes/s, done.
Resolving deltas: 100% (101/101), done.
From github.com:CommerceGov/NOAA-GFDL-MOM6
   9e328e9..50fe6e4  dev/master -> origin/dev/master
```
which means there are new commits on the server. A subsequent `git status` will show:
```
On branch dev/master
Your branch is behind 'origin/dev/master' by 20 commits, and can be fast-forwarded.
  (use "git pull" to update your local branch)

nothing to commit, working directory clean
```
Wow - someone has been busy!

Your next actions will depend on what `git status` reports. In the example above you should see [[Your branch is behind and can be fast-forwarded - git pull]].

For other workflow procedures see [[Setup and workflow for developers]]
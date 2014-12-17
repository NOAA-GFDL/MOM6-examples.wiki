# Syncing a fork with the master

These instructions assume that you are working from a fork of the master repositories **AND** have your own commits on a branch (not on dev/master). We will assume you have forked/cloned the MOM6-examples repository.

Let's say you have commits on your own branch 'user/xyz/mybranch' and you've heard that the master repository has new commits that you really really need to use. We will blend, sync and merge in two steps.

1. Sync your dev/master with the parent dev/master
  ```csh
  git checkout dev/master
  git pull https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples.git dev/master
  git push
  ```
  This syncs dev/master on your fork of MOM6-examples with the CommerceGov repository.

2. Merge the new commits on dev/master into your branch
  ```csh
  git checkout user/xyz/mybranch
  git merge dev/master
  ```
  If you have any conflicts then you will need to resolve them my editing the affected files files, `git add` those files and then `git commit` to finalize the merge. Hopefully, if you sync frequently enough, conflicts will be few and far between.

  If you are happy with the merge then you can
  ```csh
  git push
  ```
  to push your branch up to GitHub for safe keeping.

In the above commands, you can replace `MOM6-examples` with `MOM6` to sync your forked repository of the MOM6 source code.
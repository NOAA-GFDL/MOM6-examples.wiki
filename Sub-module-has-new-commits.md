# Sub module has new commits

After MOM6 (or another sub-module) as been updated by a local "commit" or a "pull", a `git status` in MOM6-examples will show you that `src/MOM6` has "new commits", e.g.:
> ```
> > git status
> # On branch dev/master
> # Changes not staged for commit:
> #   (use "git add/rm <file>..." to update what will be committed)
> #   (use "git checkout -- <file>..." to discard changes in working directory)
> #
> #	modified:   src/MOM6 (new commits)
> ```

Simply "add, commit an push" `src/MOM6` as if it were a regular file. This will mean that new clones of MOM6-examples will use the newer version of MOM6:
```
git add src/MOM6
git commit
git push
```

It is important to push MOM6 first, otherwise a new clone of MOM6-examples will point to a non-existent commit of MOM6.

For other workflow procedures see [[Workflow for developers]].
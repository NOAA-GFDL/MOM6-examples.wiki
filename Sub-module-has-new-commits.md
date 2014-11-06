# Sub module has new commits

There are two cases where a `git status` in MOM6-examples will show you that `src/MOM6` has "new commits" like this:
> ```
> > git status
> # On branch dev/master
> # Changes not staged for commit:
> #   (use "git add/rm <file>..." to update what will be committed)
> #   (use "git checkout -- <file>..." to discard changes in working directory)
> #
> #	modified:   src/MOM6 (new commits)
> ```

Either you have added commits to MOM6 or there are new commits that MOM6-examples expects MOM6 to point too. Technically, the message means that the MOM6 commit registered in MOM6-examples is not the same as is currently checkout in the `src/MOM6/` directory.

**1)** If you added commits to MOM6, then simply "add, commit and push" `src/MOM6` as if it were a regular file. This will mean that new clones of MOM6-examples will the use the newer version of MOM6:
```csh
git add src/MOM6
git commit
git push
```
It is important to push MOM6 first, otherwise a new clone of MOM6-examples will point to a non-existent commit of MOM6.

**2)** If the message appeared as a result of a `git pull` in `MOM6-examples/` then MOM6 needs to be updated. If you are in a developer mode you could just do
```csh
cd src/MOM6/
git pull
```
or as an end-user, in the `MOM6-examples/` directory do:
```csh
git submodule update src/MOM6
```
which will fetch and checkout the correct version of MOM6.

For other workflow procedures see [[Workflow for developers]].
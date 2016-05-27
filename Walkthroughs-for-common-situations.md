### I already cloned the NOAA-GFDL repos and want to make chanegs

In this case, issuing `git remote -v` will show you that "origin" points to the github.com/NOAA-GFDL repositories, e.g.:
```bash
cd MOM6-examples/
git remote -v
origin	git@github.com:NOAA-GFDL/MOM6-examples.git (fetch)
origin	git@github.com:NOAA-GFDL/MOM6-examples.git (push)
cd src/MOM6/
origin	git@github.com:NOAA-GFDL/MOM6.git (fetch)
origin	git@github.com:NOAA-GFDL/MOM6.git (push)
```

Now suppose you have made change in src/MOM6, e.g.:
```bash
git status
On branch dev/master
Your branch is up-to-date with 'origin/dev/master'.
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   src/parameterizations/vertical/MOM_geothermal.F90
```

Make sure you have forked MOM6 on GitHub by clicking "Fork" on the [MOM6 GitHub page](https://github.com/NOAA-GFDL/MOM6). On you fork page, if you click "Clone or download" (green button) you see the url for you fork. 

Inside `src/MOM/` type:
```bash
git remote add myfork git@github.com:_my_github_name_goes_here_/MOM6.git
```
where you should adjust the url to use your GitHub account name. "myfork" can be anything you like.

Create a branch, add your code and commit it:
```bash
git branch fixes_for_geothermal_emmisions_by_zombies
git checkout fixes_for_geothermal_emmisions_by_zombies
git add src/parameterizations/vertical/MOM_geothermal.F90
git commit
```

Now push to your fork with:
```bash
git push myfork
```


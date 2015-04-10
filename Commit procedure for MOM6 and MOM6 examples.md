# Commit procedure for MOM6 and MOM6 examples

The section "A core-developer working on GitHub" in the [MOM6 repository policies](https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples/wiki/MOM6-repository-policies#1-a-core-developer-working-on-github) document outlines the procedure for testing and commit in the context of one repository. This page illustrates how to make coordinate commits between two repositories, namely MOM6-examples and the sub-module MOM6. The same applies to the sub-module SIS2.

The usual workflow for code development is

1. Develop and test code

  This typically involves editing source code, compiling with all compilers, running tests with all executables and checking answers.

  Rules for commiting to dev/master are in section [Policies for dev/master](https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples/wiki/MOM6-repository-policies#policies-for-devmaster) but the highlights are:
  1. each commit compiles without errors using all sanctioned compilers.
  1. regression tests pass with all the sanctioned compilers.
  1. commits are logged following the commit logging guidelines.

1. Commit code changes to MOM6

  Commit to the MOM6 first (or the relevant sub-module) so that the new commit hash of MOM6 can be recorded with any associated changes in MOM6-examples.
  ```
cd src/MOM6
git add file1 [file2] ...
git commit
git push
```
Should there be any updates on GitHub before the `git push` then the testing procedure in 1. should be revisited. The `git push` is not immediately necessary but is will be required before a `git push` of MOM6-examples so you might as well do "push MOM6" now. Besides, the longer you leave it, the more likely you'll have to update and merge.

1. Add new version of MOM6 and new answers in MOM6-examples

If you `cd` up to MOM6-examples, a `git status` will now show that MOM6 has "(new commits)", e.g.:
> ```
> > git status
> # On branch dev/master
> # Changes not staged for commit:
> #   (use "git add/rm <file>..." to update what will be committed)
> #   (use "git checkout -- <file>..." to discard changes in working directory)
> #
> #	modified:   ice_ocean_SIS/OM4_025/timestats.gnu
> #	modified:   ice_ocean_SIS/OM4_025/timestats.intel
> #	modified:   ice_ocean_SIS/OM4_025/timestats.pgi
> #	modified:   src/MOM6 (new commits)
> ```

In this example, the new code we just pushed to MOM6 corrected a bug and changed the answers in OM4_025. The new answers should and new version of MOM6 should be committed together:
```
git add -u ice_ocean_SIS/OM4_025/timestats.*
git add src/MOM6
git commit
git push
```

In the instance where the answers did not change then a `git status` will show you that only `src/MOM6` (has new commits), i.e.:
> ```
> > git status
> # On branch dev/master
> # Changes not staged for commit:
> #   (use "git add/rm <file>..." to update what will be committed)
> #   (use "git checkout -- <file>..." to discard changes in working directory)
> #
> #	modified:   src/MOM6 (new commits)
> ```

Simply adding and commit `src/MOM6` will mean MOM6-examples is using the latest version of MOM6:
```
git add src/MOM6
git commit
git push
```

For other workflow procedures see [[Workflow for developers]].

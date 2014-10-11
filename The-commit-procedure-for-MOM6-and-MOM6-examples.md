# The commit procedure for MOM6 and MOM6 examples

The section "A core-developer working on GitHub" in the [MOM6 repository policies](https://github.com/CommerceGov/NOAA-GFDL-MOM6/wiki/MOM6-repository-policies#1-a-core-developer-working-on-github) document outlines the procedure for testing and commit in the context of one repository. This page illustrates how to make coordinate commits between two repositories, namely MOM6-examples and the sub-module MOM6. The same applies to the sub-module SIS2.

The usual workflow for code development is

1. Develop and test code

  This typically involves editing source code, compiling with all compilers, running tests with all executables and checking answers.

  Rules for commiting to dev/master are in section [Policies for dev/master](https://github.com/CommerceGov/NOAA-GFDL-MOM6/wiki/MOM6-repository-policies#policies-for-devmaster) but the highlights are:
  1. each commit compiles without errors using all sanctioned compilers.
  1. regression tests pass with all the sanctioned compilers.
  1. commits are logged following the commit logging guidelines.

1. Commit code changes to MOM6

  We commit to the sub-module first so that the new commit hash of MOM6 can be recorded with any associated changes in MOM6-examples.
  ```
cd src/MOM6
git add file1 [file2] ...
git commit
git fetch
git push
```
Should there be any updates before the `git push` then the testing procedure in 1. should be revisited. The `git push` is not immediately necessary but is required before a `git push` of MOM6-examples.

1. Commit new version of MOM6 and new answers in MOM6-examples

If you `cd` up to MOM6-examples, a `git status` will now show that MOM6 has "(new commits)". 

This last step is due to the use of sub-modules and is a second step regardless of 

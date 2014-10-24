# Setup for developers

"Developers" refers to those with write-permissions to the _CommerceGov/NOAA-GFDL-*_ repositories. Write-permission to these repositories is restricted to NOAA employees and contractors. To collaborate on code see the [[Setups for collaborators]] page.

When you clone MOM6-examples, the sub-modules will be in detached states pointing to a specific version for each sub-module. This is __important and powerful__; these particular versions on MOM6 and SIS2 are what were used to obtain the regression tests in MOM6-examples. It means whenever an end-user clones the repository (or updates) they automatically get the correct version of each sub-module.

However, as a developer you will probably want to edit code in the sub-modules and since the sub-modules have specific versions checked out, you will need to checkout a branch instead. Type:
```
(cd src/MOM6; git checkout dev/master)
(cd src/SIS2; git checkout dev/master)
```
Under most circumstances, a `git status` in MOM6-examples will reveal that nothing appears to have changed. That is because the HEAD of dev/master on all repositories are in sync and consistent with those recorded in MOM6-examples. If you ever issue a `git submodule update` then the submodule(s) will be reset to the appropriate detached state.

You probably now need to return to the main [wiki page](../Home)
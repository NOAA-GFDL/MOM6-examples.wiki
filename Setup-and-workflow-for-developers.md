# Setup and workflow for developers

## Switch your sub-modules to dev/master

When you clone MOM6-examples, the sub-modules will be in detached states pointing to a specific version for each sub-module. This is __important and powerful__; these particular versions on MOM6 and SIS2 are what were used to obtain the regression tests in MOM6-examples. However, as a developer you will probably want to edit code in the sub-modules in which case:
```
(cd src/MOM6; git checkout dev/master)
(cd src/SIS2; git checkout dev/master)
```
Under most circumstances, a `git status` in MOM6-examples will reveal that nothing appears to have changed. That is because the HEAD of dev/master on all repositories are in sync and consistent with those recorded in MOM6-examples. If you ever issue a `git submodule update` then the submodule(s) will be reset to the appropriate detached state.

## Bits of your workflow

There are many combinations of operations a developer might have to enact which in combination can be made more succinct than follows. Here, we have atomized some operations into self-contained steps from which a developer can build more sophisticated operations.

6. [[Setup and workflow for developers]]
  1. [[git status and fetch]]
  1. [[Your branch is behind and can be fast-forwarded - git pull]]
  1. [[The commit procedure for MOM6 and MOM6-examples]]
  1. [[Your branch is ahead - git push]]
  1. [[Your branch has diverged - git pull --rebase]]
  1. [[Sub-module has modified content]]
  1. [[Sub-module has new commits]]
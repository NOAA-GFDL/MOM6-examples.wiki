# Developers Guide / How to Contribute

MOM6 is an open source project. This means that it relies on a global community of users and developers to maintain and improve the model. It is lisenced under the [[GPLv3|https://www.gnu.org/licenses/quick-guide-gplv3.html]]. If you use MOM6 and find anything that needs fixing, or make changes that you think could be useful to others, please contribute to the source code!

MOM6 uses [[Github|https://github.com]] to manage collaboration. If you are not familiar with GitHub, don't worry, there's lots of excellent documentation out there. For example these [[guides|https://guides.github.com/]], in particular contributing to an open source project is explained [[here|https://guides.github.com/activities/contributing-to-open-source/]].

## Setting up your repositories

### Collaborators


### NOAA employees and contractors

If you have write access to the CommerceGov/NOAA-GFDL-* repositories then simply:
```
git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
```
When you do this, the sub-modules under MOM-examples will be in detached states pointing to a specific version for each sub-module. This is __important and powerful__; these particular versions on MOM6 and SIS2 are what were used to obtain the regression tests in MOM6-examples. It means whenever an end-user clones the repository (or updates) they automatically get the correct version of each sub-module.

However, as a developer you will probably want to edit code in the sub-modules and since the sub-modules have specific versions checked out, you will need to checkout a branch instead. Type:
```
(cd src/MOM6; git checkout dev/master)
(cd src/SIS2; git checkout dev/master)
```
Under most circumstances, a `git status` in MOM6-examples will reveal that nothing appears to have changed. That is because the HEAD of dev/master on all repositories are in sync and consistent with those recorded in MOM6-examples. If you ever issue a `git submodule update` then the submodule(s) will be reset to the appropriate detached state.

## Workflow

### Collaborators

### NOAA employees and contractors

## Testing

## Policies


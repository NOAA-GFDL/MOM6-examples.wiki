# Installing MOM6 and SIS2

## Your environment
First be sure you have access to ```git```. On the _gaea_ machine you might need to do:
```
module load git
setenv CVS_RSH gsissh
```
where the last line makes sure you are using the globus transport protocols instead of ssh.

### `git` version
It is helpful to have a recent version of `git`. Some features such as _sub-modules_ are relatively new. GitHub recommend to use at least version 1.7.10. Use
```
git --version
```
to find out what version you have.

### Your ```git``` configuration
Be sure that you have configured ```git``` correctly. __You only have to do this once ever per platform__. You must let git know your full name and email as they should appear in commits and requests:
```
git config --global user.name "Robert Griffies"
git config --global user.email "Robert.Griffies@noaa.gov"
```

### Where to download/install
On the _gaea_ platform all files must be visible to the compute nodes in order to run a simulation and so the files are best placed on the lustre file system. Be aware that many parts of the lustre file system are swept. To avoid having files swept work in the unswept area, e.g.:
```
cd /lustre/f1/unswept/Stephen.Hallberg/
```
then execute the clone procedure detailed next.

## Obtaining MOM6 and SIS2
Although [MOM6](https://github.com/CommerceGov/NOAA-GFDL-MOM6) and [SIS2](https://github.com/CommerceGov/NOAA-GFDL-SIS2) source code reside on their own independent repositories, you can obtain them with a recursive clone of the MOM6-examples repository.
```
git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
```
__That's it!__ You should now have MOM6 and SIS2 and all the configuration data for numerous examples.

Check that there is source code under `src/MOM6/`, `src/SIS2/` and `src/FMS/`. If not then you might have an older version of git and will need to read the comments below.

Next you should see [[Obtaining make templates from FRE]].

***
#### Comment
By way of explanation, the above one line is equivalent to the follow steps:
```
git clone git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
cd MOM6-examples
git submodule init
git submodule update
```
where the last line in turn is equivalent to
```
git submodule update src/FMS
git submodule update src/MOM6
git submodule update src/SIS2
git submodule update tools/matlab/gtools
git submodule update tools/python/025gridGeneration/MIDAS
```
Knowing this, you can avoid downloading various of the submodules. For instance, you could just clone MOM6-examples and none of the submodules by stopping before the ```git submodule init```.

#### Tip
Turn on "colors" in git for with:
```
git config --global color.ui true
```
Choose `tkdiff` for difftool and avoid prompts:
```
git config --global diff.tool tkdiff
git config --global difftool.prompt false
```

Next see [[Obtaining make templates from FRE]]
# Installing MOM6 and SIS2

### Check that `git` is configured
Be sure that `git` is setup and that you can "talk" to GitHub. See [[git configuration and environment]] for details.

### Where to download/install
On the _gaea_ platform all files must be visible to the compute nodes in order to run a simulation and so the files are best placed on the lustre file system. Be aware that many parts of the lustre file system are swept (i.e., your files are erased). To avoid having files swept, it is best to use the unswept area, e.g.:
```
cd /lustre/f1/unswept/Stephen.Hallberg/
```
then execute the clone procedure detailed next. Note that the lustre file system is **NOT** backed up. The home file system is backed up but of limited size, and since it is not visible from the compute nodes, using home is more difficult.

Use `git` to **push to GitHub regularly** when your source and edits are on a non-backed up file system (like lustre).

On other HPC systems you will need to find an appropriate location to store your files.

### Cloning the repositories

MOM6 is separated into two repositories, MOM6-examples and MOM6. MOM6 contains the source code only and is a sub-module of MOM6-examples which is a "super repository". SIS2 is also a sub-module of MOM6-examples. Cloning MOM6-examples is typically sufficient to get everything you need. However, depending on your use-case you might need to make adjustments to the default setup. Follow each of these steps to get a complete installation.

  1. [[Clone MOM6-examples]]
    1. [[Forking MOM6]]
    1. [[Forking SIS2]]
    1. [[Cloning FMS and setting your versions]]
    1. More info on [[Setups for collaborators]]
  1. [[Obtaining make templates from FRE]]
  1. [[Obtaining other components for coupled models]]
  1. [[Obtaining INPUT data sets]]
  1. [[Setup for developers]] (with write-access on GitHub)


Next you should see [[Clone MOM6-examples]], [[Compiling MOM6 in ocean only mode]], [[Compiling MOM6 in MOM6 SIS2 coupled mode]], or return [[Home]].
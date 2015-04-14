# Getting Started

There are four broad steps in this section. Each step may differ slightly depending on your platform.

  1. [Downloading the source code and related tools.](#Downloading)
  2. [Compiling the models.](#Compilation)
  3. Running a test case.
  4. Checking your results. 

## Downloading

### Check that `git` is configured

Most of the source code is hosted on GitHub. Check that `git` is setup on your maching and that you can "talk" to GitHub. See [[git configuration and environment]] for details.

### Where to download/install

All files need to be visible to the compute nodes on your machine. For example on the _gaea_ platform the files are best placed on the lustre file system. Be aware that many parts of the lustre file system are swept (i.e., your files are erased). To avoid having files swept, it is best to use the unswept area, e.g.:
```
cd /lustre/f1/unswept/Stephen.Hallberg/
```
Note that the lustre file system is **NOT** backed up. The home file system is backed up but of limited size, and since it is not visible from the compute nodes, using home is more difficult.

In general if you are making changes to the source code it's important to use `git` to **push to GitHub regularly**. This is especially true when your source and edits are on a non-backed up file system (like lustre).

If you are running the model on a desktop/laptop then it doesn't matter where you put the source. 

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

## Compilation

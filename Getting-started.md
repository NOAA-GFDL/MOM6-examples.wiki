# Getting Started

There are four broad steps in this section. Each step may differ slightly depending on your platform.

  1. [Downloading the source code and related tools.](#Downloading)
  2. [Compiling the models.](#Compilation)
  3. [Running a test case.](#Running)
  4. [Checking your results.](#Check-your-results)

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

If you are running the model on a desktop/laptop then it shouldn't matter where you put the source. 

### Cloning the source repositories

The source code is split across several repositories. These are arranged in a hierarchy with MOM6-examples at the top as a "super repository", and the other repositories configured as submodules. The rational for this can be found [[here|About-MOM6-examples]].

If you are a developer or contributor then the source code needs to be downloaded in a particular way, see the [[Developer's Guide|Developers-guide]]. Otherwise, it's simple, just do:

```
git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
```

This will download (clone) the NOAA-GFDL-MOM6-examples repository and all it's submodules into a directory called MOM6-examples. This repository contains various example configurations references the specific versions of sub-modules, namely FMS, MOM6 and SIS2.

## Compilation

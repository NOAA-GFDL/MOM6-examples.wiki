# Getting Started

There are four broad steps in this section. Each step may differ slightly depending on your platform.

  1. [Downloading the source code and related tools.](#Downloading)
  2. [Compiling the models.](#Compilation)
  3. [Running a test case.](#Running)
  4. [Checking your results.](#Check-your-results)

## Downloading

### Check that `git` is configured

Most of the source code is hosted on GitHub. Check that `git` is setup on your machine and that you can "talk" to GitHub. See [[git configuration and environment]] for details.

### Where to download/install

All files need to be visible to the compute nodes on your machine. For example on the _gaea_ platform the files are best placed on the lustre file system. Be aware that many parts of the lustre file system are swept (i.e., your files are erased). To avoid having files swept, it is best to use the unswept area, e.g.:
```
cd /lustre/f1/unswept/Stephen.Hallberg/
```
Note that the lustre file system is **NOT** backed up. The home file system is backed up but of limited size, and since it is not visible from the compute nodes, using home is more difficult.

In general if you are making changes to the source code it's important to use `git` to **push to GitHub regularly**. This is especially true when your source and edits are on a non-backed up file system (like lustre).

If you are running the model on a desktop/laptop then it shouldn't matter where you put the source. 

### Cloning the source repositories

The source code is split across several repositories. These are arranged in a hierarchy with MOM6-examples at the top as a "super repository", and the other repositories configured as submodules. The for this can be found [[here|About-MOM6-examples]].

If you are a developer or contributor then the source code needs to be downloaded in a particular way, see the [[Developer's Guide|Developers-guide]]. Otherwise it's simple, just do:

```
git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
```

This will download (clone) the NOAA-GFDL-MOM6-examples repository and all it's submodules into a directory called MOM6-examples. This repository contains example configurations and references the the necessary sub-modules: FMS, MOM6 and SIS2.

From here on, all commands will take place within the `MOM6-examples` directory you just created (or the name you chose instead of `MOM6-examples`).

If you wish to download additional model components such as land or atmosphere models, see [[here|Obtaining-other-components]].

### Downloading build tools and templates

MOM6 relies on a the Flexible Runtime Environment (FRE) to help with the build process. FRE provides tools and make templates needed to compile MOM6 and other GFDL model components.

This step will create two directories "site/" and "bin/" which you can place wherever you want. In these instructions we will place them under a new build/ directory within MOM6-examples:
```
cd MOM6-examples
mkdir build
cd build
```
If you are on the _gaea_ platform, and can reach the GFDL CVS server, then from the "/build" directory execute the commands:
```
module use -a /ncrc/home2/fms/local/modulefiles
module load fre
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -r fre-commands-bronx-7 -P -d site fre/fre-commands/site
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -r fre-commands-bronx-7 -P -d bin bin-pub
```
Otherwise, you can download and unpack a tarball of these tools:
```
wget ftp.gfdl.noaa.gov:/pub/aja/FRE_bin+site_bronx-7.tgz
tar vxf FRE_bin+site_bronx-7.tgz
```

### Having trouble with the download step?

Please see further explanation and some common problems [[here|Compilation-problems]]

## Compilation

### Setting up the compile environment

The first step is to ensure that you have all the necessary prerequisites installed. As a minimum you'll need: a fortran compiler (such as gfortran), an MPI implementation (such as openmpi or mpich2), and the netcdf libraries/headers. Here are some instructions for specific platforms: [[gaea|Gaea-build-setup]], [[generic ubuntu|Ubuntu-build-setup]].

### Compiling FMS

### MOM6 only

### MOM6 and SIS2




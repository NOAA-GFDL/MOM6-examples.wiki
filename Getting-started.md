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

The source code is split across several repositories. These are arranged in a hierarchy with MOM6-examples at the top as a "super repository", and the other repositories configured as submodules. The rationale for this can be found [[here|About-MOM6-examples]].

If you are a developer or contributor then the source code needs to be downloaded in a particular way, see the [[Developer's Guide|Developers-guide]]. Otherwise it's simple, just do:

```
git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
```

This will download (clone) the NOAA-GFDL-MOM6-examples repository and all it's submodules into a directory called MOM6-examples. This repository contains example configurations and references the necessary sub-modules: FMS, MOM6 and SIS2.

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
Otherwise, you can download and unpack a tarball with:
```
wget ftp.gfdl.noaa.gov:/pub/aja/FRE_bin+site_bronx-7.tgz
tar vxf FRE_bin+site_bronx-7.tgz
```

### Having trouble with the download step?

Please see further explanation and some common problems [[here|Download-problems]]

## Compilation

### Setting up the compile environment

The first step is to ensure that you have all the necessary prerequisites installed. As a minimum you'll need: a fortran compiler (such as gfortran), an MPI implementation (such as openmpi or mpich2), and the netcdf libraries/headers. Here are some instructions for specific platforms: [[gaea|Set-up-a-compiler-environment]], [[generic ubuntu|Set-up-a-compiler-environment]]. Feel free to add instructions for your platform if they differ considerably from the above.

### Compiling the FMS shared code

It is best to compile the shared code separately from the model code (proves quicker when building multiple versions of the model):
```
mkdir -p build/intel/shared/repro/
(cd build/intel/shared/repro/; rm -f path_names; \
../../../bin/list_paths ../../../../src/FMS; \
mv path_names path_names.orig; egrep -v "coupler" path_names.orig > path_names; \
../../../bin/mkmf -t ../../../site/ncrc/intel.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)
```
The above creates the file ```build/intel/shared/repro/Makefile``` which you can use to build the fms library:
```
(cd build/intel/shared/repro/; source ../../env; make NETCDF=4 REPRO=1 libfms.a)
```
which creates the file `build/intel/shared/repro/libfms.a`. This is a library that we will link to after compiling the MOM6 source code.  Note that to create a debug compilation, change "repro" to "debug". 

### Compiling MOM6 without SIS2

With the FMS library compiled, you can now setup a compilation folder for the MOM6 code:
```
mkdir -p build/intel/ocean_only/repro/
(cd build/intel/ocean_only/repro/; rm -f path_names; \
../../../bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/; \
../../../bin/mkmf -t ../../../site/ncrc/intel.mk -o '-I../../shared/repro' -p 'MOM6 -L../../shared/repro -lfms' -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)
```
This step creates the "pathnames" file, which lists the source code that will be compiled. One generally does NOT need to recreate the Makefile or path_names files. But if any new module has been added, or there have been changes to the dependencies between modules (e.g., changed use statements), THEN one needs to recreate the path_names file, using the commands listed above.

Finally, compile the MOM6 ocean-only model with:
```
(cd build/intel/ocean_only/repro/; source ../../env; make NETCDF=4 REPRO=1 MOM6)
```
A successful compilation will yield the file `build/intel/ocean_only/repro/MOM6`.

### Compiling MOM6 in MOM6-SIS2 coupled mode

This step is an alternative to the above "Compiling MOM6 without SIS2". It will only work if you have access to the SIS2 model and downloaded it successfully.

```
mkdir -p MOM6-examples/build/intel/ice_ocean_SIS2/repro/
(cd MOM6-examples/build/intel/ice_ocean_SIS2/repro/; rm -f path_names; ../../../../../MOM6-examples/build/bin/list_paths ./ ../../../../../MOM6-examples/src/MOM6/config_src/{dynamic,coupled_driver} ../../../../../MOM6-examples/src/MOM6/src/{*,*/*}/ ../../../../../MOM6-examples/src/{atmos_null,coupler,land_null,ice_param,SIS2,FMS/coupler,FMS/include})
(cd MOM6-examples/build/intel/ice_ocean_SIS2/repro/; ../../../../../MOM6-examples/build/bin/mkmf -t ../../../../../MOM6-examples/build/site/ncrc/intel.mk -o '-I../../shared/repro' -p 'MOM6 -L../../shared/repro -lfms' -c '-Duse_libMPI -Duse_netCDF -DSPMD -DUSE_LOG_DIAG_FIELD_INFO' path_names )
(cd MOM6-examples/build/intel/ice_ocean_SIS2/repro/; rm -f MOM6)
```

Finally, compile the MOM6 sea ice-ocean coupled model with:
```
(cd MOM6-examples/build/intel/ocean_only/repro/; source ../../env; make NETCDF=4 REPRO=1 MOM6)

```
A successful compilation will yield the file `build/intel/ice_ocean_SIS2/repro/MOM6`.

### Having trouble with the compilation steps?

For further explanation and answers to common problems with compilation see: [[Compilation problems|Compilation-problems]].

## Running the model



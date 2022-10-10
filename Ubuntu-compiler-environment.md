# Supplementary instructions for Ubuntu Linux environments

These instructions closely follow the instructions outlined for GFDL's HPC platforms using FMS's `mkmf` tool for creating a Makefile.

## Ubuntu versions (read!)

Each release of Ubuntu has different version of the compilers and libraries. There is an mkmf template for each version of Ubuntu.

- Ubuntu 22.04.1 "Jammy Jellyfish", use `mkmf/templates/linux-ubuntu-jammy-gnu.mk`
- Ubuntu 20.04.5 "Focal Fossa", use `mkmf/templates/linux-ubuntu-focal-gnu.mk`
- Ubuntu 18.04.6 "Bionic Beaver", use `mkmf/templates/linux-ubuntu-bionic-gnu.mk`
- Ubuntu 16.04.07 "Xenial Xerus", use `mkmf/templates/linux-ubuntu-xenial-gnu.mk`
- Ubuntu 14.04.06 "Trusty Tahr", use `mkmf/templates/linux-ubuntu-xenial-gnu.mk`

The instructions below use "jammy" which have been tested on Ubuntu 22.04.01 LTS.

## Setup a compiler environment on Ubuntu

Execute the following commands to install the compilation prerequisites on an Ubuntu machine:

```bash
sudo apt install make gfortran netcdf-bin libnetcdf-dev libnetcdff-dev openmpi-bin libopenmpi-dev
```

## Create a blank `env` file

The following commands make use of a file `build/gnu/env` that can contain any local environment changes need for compilation:
```bash
mkdir -p build/gnu
echo > build/gnu/env
```

## Building libfms.a
To build the Makefile use:
```bash
mkdir -p build/gnu/shared/repro/
(cd build/gnu/shared/repro/; rm -f path_names; \
../../../../src/mkmf/bin/list_paths -l ../../../../src/FMS; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/linux-ubuntu-jammy-gnu.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)
```
To build the FMS library (libfms.a):
```bash
(cd build/gnu/shared/repro/; source ../../env; make NETCDF=3 REPRO=1 libfms.a -j)
```

## Building the ocean-only MOM6 executable
To create the Makefile for compiling MOM6:
```bash
mkdir -p build/gnu/ocean_only/repro/
(cd build/gnu/ocean_only/repro/; rm -f path_names; \
../../../../src/mkmf/bin/list_paths -l ./ ../../../../src/MOM6/{config_src/infra/FMS1,config_src/memory/dynamic_symmetric,config_src/drivers/solo_driver,config_src/external,src/{*,*/*}}/ ; \
../../../../src/mkmf/bin/mkmf -t ../../../../src/mkmf/templates/linux-ubuntu-jammy-gnu.mk -o '-I../../shared/repro' -p 'MOM6 -L../../shared/repro -lfms' -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)
```
To build the MOM6 executable:
```bash
(cd build/gnu/ocean_only/repro/; source ../../env; make NETCDF=3 REPRO=1 MOM6 -j)
```

## Run MOM6 ocean-only
For any example in `ocean_only/` that does NOT have an `INPUT/` directory, e.g. double_gyre:
```bash
cd ocean_only/double_gyre/
mkdir RESTART
mpirun -np 4 ../../build/gnu/ocean_only/repro/MOM6
```

## Ubuntu platform notes
**14.10**: nc-config within the template will work fine.

**15.10**: We noticed that you also need to install the package **libnetcdff-dev** and change **nc-config** to **nf-config** within the template file.

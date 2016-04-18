# Supplementary instructions for Fedora Linux environments
Noted differences between Fedora Core (FC) 21 and Fedora Core 23.  Useful commands to find
the software we need to compile MOM6.
* Package management: FC21: **yum**, FC23: **dnf**
* List files in a package: FC21: **rpm -ql [pkg]**, FC23: **dnf repoquery -l [pkg]**
* FC21: pkg-config configuration files are not available for openmpi, see below.

These instructions closely follow the instructions outlined for GFDL's HPC platforms.

## Setup a compiler environment on Fedora

Execute the following commands to install the compilation prerequisites on an Fedora machine:

```bash
sudo dnf install csh
sudo dnf install make
sudo dnf install gcc-gfortran
sudo dnf install openmpi
sudo dnf install openmpi-devel
sudo dnf install netcdf
sudo dnf install netcdf-devel
sudo dnf install netcdf-fortran
sudo dnf install netcdf-fortran-devel
sudo dnf install netcdf-fortran-openmpi
sudo dnf install netcdf-fortran-openmpi-devel
```

Other recommended tools to use git, X windows via SSH and syntax colored vim (restart shell session: logout and login again):
```bash
sudo dnf install git
sudo dnf install xauth
sudo dnf install xterm
sudo dnf install vim-enhanced
```

## Install the MOM6 source tree

You are ready to use **git** to download and setup the code repository on the AWS instance.

## Create a blank `env` file

The following commands make use of a file `build/gnu/env` that can contain any local environment changes need for compilation:
```bash
mkdir -p build/gnu
echo > build/gnu/env
```

### Example contents of env using bash
```bash
# Need openmpi path before all other paths to get correct nc-config for netcdf with openmpi
export PATH=/usr/lib64/openmpi/bin:${PATH}
export PKG_CONFIG_PATH=${PKG_CONFIG_PATH}:/usr/lib64/openmpi/lib/pkgconfig
```

## Create a copy of the linux-gnu template and modify

For FC21:
```bash
cd build/mkmf/templates
cp linux-gnu.mk linux-gnu-fedora21.mk
# The only real difference is supplying include file and library paths instead
# of using pkg-config.  Replace (-) lines with (+) lines.   Use different paths
# if you installed netcdf or openmpi in other locations.
-FFLAGS += $(shell pkg-config --cflags-only-I opmi-c)
+FFLAGS += -I/usr/include/openmpi-x86_64 -I/usr/include/openmpi-x86_64/

-CFLAGS += $(shell pkg-config --cflags-only-I opmi-c)
+CFLAGS += -I/usr/include/openmpi-x86_64 -I/usr/include/openmpi-x86_64/
 
-LIBS := $(shell nc-config --flibs) $(shell pkg-config --libs opmi-f90)
+LIBS := $(shell nc-config --flibs) -L/usr/lib64/openmpi/lib
```

For FC23:
```bash
cd build/mkmf/templates
cp linux-gnu.mk linux-gnu-fedora23.mk
# Since we chose to using openmpi in this example, change references of mpich2-* to ompi-*
# in linux-gnu-fedora23.mk
```

**NOTE**: Change the template to linux-gnu-fedora21.mk for FC21 as needed in the following examples.

## Building libfms.a
To build the Makefile use:
```bash
mkdir -p build/gnu/shared/repro/
(cd build/gnu/shared/repro/; rm -f path_names; \
../../../mkmf/bin/list_paths ../../../../src/FMS; \
../../../mkmf/bin/mkmf -t ../../../mkmf/templates/linux-gnu-fedora23.mk -p libfms.a -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)
```

To build the FMS library (libfms.a):

csh/tcsh:
```bash
(cd build/gnu/shared/repro/; source ../../env; make NETCDF=3 REPRO=1 FC=mpif90 CC=mpicc libfms.a -j)
```

bash:
```bash
(cd build/gnu/shared/repro/; . ../../env; make NETCDF=3 REPRO=1 FC=mpif90 CC=mpicc libfms.a -j)
```

Notice the addition of `FC=mpif90` and `CC=mpicc` above, which is necessary to find the MPI header files.

## Building the ocean-only MOM6 executable
To create the Makefile for compiling MOM6:
```bash
mkdir -p build/gnu/ocean_only/repro/
(cd build/gnu/ocean_only/repro/; rm -f path_names; \
../../../mkmf/bin/list_paths ./ ../../../../src/MOM6/{config_src/dynamic,config_src/solo_driver,src/{*,*/*}}/ ; \
../../../mkmf/bin/mkmf -t ../../../mkmf/templates/linux-gnu-fedora23.mk -o '-I../../shared/repro' -p 'MOM6 -L../../shared/repro -lfms' -c "-Duse_libMPI -Duse_netCDF -DSPMD" path_names)
```
To build the MOM6 executable:

csh/tcsh:
```bash
(cd build/gnu/ocean_only/repro/; source ../../env; make NETCDF=3 REPRO=1 FC=mpif90 LD=mpif90 MOM6 -j)
```

bash:
```bash
(cd build/gnu/ocean_only/repro/; . ../../env; make NETCDF=3 REPRO=1 FC=mpif90 LD=mpif90 MOM6 -j)
```

This time note the addition of `LD=mpif90`.

## Run MOM6 ocean-only
For any example in `ocean_only/` that does NOT have an `INPUT/` directory, e.g. double_gyre:

csh/tcsh:
```bash
cd ocean_only/double_gyre/
mkdir RESTART
(source ./../../build/gnu/env ; mpirun -np 4 ../../build/gnu/ocean_only/repro/MOM6)
```

bash:
```bash
cd ocean_only/double_gyre/
mkdir RESTART
(. ./../../build/gnu/env ; mpirun -np 4 ../../build/gnu/ocean_only/repro/MOM6)
```

# A successful run should look similar.
## This was run on an Amazon AWS instance type **m4.xlarge**.
```bash
[fedora@ip-10-0-0-150 double_gyre]$ (. ./../../build/gnu/env ; mpirun -np 4 ../../build/gnu/ocean_only/repro/MOM6)
NOTE from PE     0: MPP_DOMAINS_SET_STACK_SIZE: stack size set to    32768.
&MPP_IO_NML
 HEADER_BUFFER_VAL=      16384,
 GLOBAL_FIELD_ON_ROOT_PE=T,
 IO_CLOCKS_ON=F,
 SHUFFLE=          0,
 DEFLATE_LEVEL=         -1,
 /
NOTE from PE     0: MPP_IO_SET_STACK_SIZE: stack size set to     131072.
NOTE from PE     0: ======== Model being driven by MOM_driver ========
NOTE from PE     0: callTree: o Program MOM_main, MOM_driver.F90
NOTE from PE     0: open_param_file: MOM_input has been opened successfully.
NOTE from PE     0: open_param_file: MOM_override has been opened successfully.
 MOM domain decomposition
whalo =    4, ehalo =    4, shalo =    4, nhalo =    4
  X-AXIS =   22  22
  Y-AXIS =   20  20
NOTE from PE     0: diag_manager_mod::diag_manager_init: prepend_date only supported when diag_manager_init is called with time_init present.
 MOM domain decomposition
whalo =    4, ehalo =    4, shalo =    4, nhalo =    4
  X-AXIS =   22  22
  Y-AXIS =   20  20

WARNING from PE     0: depth_list_setup: ./Depth_list.nc does not exist.  Creating a new file.


WARNING from PE     0: depth_list_setup: ./Depth_list.nc does not exist.  Creating a new file.

MOM Day       0.000      0: En 1.424331E-13, MaxCFL  0.00000, Mass 5.288178268008E+18
    Total Energy: 4126FC775E10DF73  7.5321168372247962E+05
    Total Mass:   5.2881782680077681E+18, Change:   0.0000000000000000E+00 Error:  0.00000E+00 ( 0.0E+00)
MOM Day       1.000     72: En 4.580432E-06, MaxCFL  0.00023, Mass 5.288178268008E+18
    Total Energy: 42B607A80A851DA8  2.4222139843869656E+13
    Total Mass:   5.2881782680077681E+18, Change:  -1.7202096100332227E+01 Error: -1.72021E+01 (-3.3E-18)
MOM Day       2.000    144: En 8.958206E-06, MaxCFL  0.00040, Mass 5.288178268008E+18
    Total Energy: 42C58AE53347E6F6  4.7372590026701922E+13
    Total Mass:   5.2881782680077681E+18, Change:  -6.7986416459937118E+01 Error: -6.79864E+01 (-1.3E-17)
MOM Day       3.000    216: En 1.166708E-05, MaxCFL  0.00045, Mass 5.288178268008E+18
    Total Energy: 42CC0E8B5CE0CE90  6.1697586479517125E+13
    Total Mass:   5.2881782680077681E+18, Change:   1.2942244735786460E+01 Error:  1.29422E+01 ( 2.4E-18)
MOM Day       4.000    288: En 1.542296E-05, MaxCFL  0.00044, Mass 5.288178268008E+18
    Total Energy: 42D28B60D5896B84  8.1559337444782062E+13
    Total Mass:   5.2881782680077681E+18, Change:  -1.6385457801725806E+01 Error: -1.63855E+01 (-3.1E-18)
MOM Day       5.000    360: En 1.826022E-05, MaxCFL  0.00053, Mass 5.288178268008E+18
    Total Energy: 42D5F4B97D5D657A  9.6563312817557906E+13
    Total Mass:   5.2881782680077681E+18, Change:   3.7420734548125125E+01 Error:  3.74207E+01 ( 7.1E-18)
MOM Day       6.000    432: En 2.397431E-05, MaxCFL  0.00062, Mass 5.288178268008E+18
    Total Energy: 42DCD397A5E19F86  1.2678043163199809E+14
    Total Mass:   5.2881782680077681E+18, Change:  -3.8078863737074414E+01 Error: -3.80789E+01 (-7.2E-18)
MOM Day       7.000    504: En 2.927962E-05, MaxCFL  0.00073, Mass 5.288178268008E+18
    Total Energy: 42E19A5109E630FC  1.5483585791219988E+14
    Total Mass:   5.2881782680077681E+18, Change:  -3.5114098448941945E+01 Error: -3.51141E+01 (-6.6E-18)
MOM Day       8.000    576: En 3.486441E-05, MaxCFL  0.00081, Mass 5.288178268008E+18
    Total Energy: 42E4F5D995BB60E9  1.8436920009395928E+14
    Total Mass:   5.2881782680077681E+18, Change:  -6.0992962031751858E+00 Error: -6.09930E+00 (-1.2E-18)
MOM Day       9.000    648: En 4.195565E-05, MaxCFL  0.00090, Mass 5.288178268008E+18
    Total Energy: 42E9393C9CAC77FB  2.2186896584799984E+14
    Total Mass:   5.2881782680077681E+18, Change:   5.1411840814233216E+01 Error:  5.14118E+01 ( 9.7E-18)
MOM Day      10.000    720: En 4.604729E-05, MaxCFL  0.00100, Mass 5.288178268008E+18
    Total Energy: 42EBAEF71B9AA7C1  2.4350627232697403E+14
    Total Mass:   5.2881782680077681E+18, Change:  -1.9384762671898812E+01 Error: -1.93848E+01 (-3.7E-18)
                              20160303 021817.112: Memuse(MB) at Memory HiWaterMark=  2.961E+01  3.179E+01  8.867E-01  3.028E+01
 MPP_DOMAINS_STACK high water mark=        3680

Tabulating mpp_clock statistics across      4 PEs...

                                          tmin          tmax          tavg          tstd  tfrac grain pemin pemax
Total runtime                         6.297580      6.297614      6.297589      0.000014  1.000     0     0     3
Initialization                        0.186913      0.186938      0.186931      0.000011  0.030     0     0     3
Main loop                             6.104750      6.104802      6.104788      0.000022  0.969     0     0     3
Termination                           0.003049      0.003173      0.003083      0.000052  0.000     0     0     3
 MPP_STACK high water mark=           0
```

# Supplemental instructions on how to start a single instance on the Amazon Web Services (AWS) Elastic Compute Cloud (EC2)

For Fedora Core 23 (FC23), several pre-constructed base images are available from the Community AMIs.  The **ami** name will be different for different compute regions and zones.  By searching on "Fedora-Cloud-Base-23" you can see all the different zones and types available.  Linux Amazon Machine Images use one of two types of virtualization: paravirtual (PV) or hardware virtual machine (HVM). The main difference between PV and HVM AMIs is the way in which they boot and whether they can take advantage of special hardware extensions (CPU, network, and storage) for better performance.  For example, the image ami-20203441 is a HVM image which can take advantage of the special hardware extensions.

Reference: Nic Hannah, http://nh.id.au/run-an-ocean-model-in-30-mins.html

**Author note**: Once you have an account established with Amazon AWS and are familiar with how to request and login to the instance, it does literally take 30 minutes or less to run the above example.
# Obtaining make templates and tools
The Flexible Runtime Environment (FRE) provides the tools and make templates needed to compile MOM6 and other GFDL model components.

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
This is what the directory tree now looks like:
> ```
> % cd ../
> % tree -d -L 2
> .
> |-- build
> |   |-- bin
> |   `-- site
> |-- coupled_AM2_LM2_SIS
> |   |-- AM2_MOM6i_1deg
> |   `-- CM2G63L
> |-- coupled_AM2_LM3_SIS
> |   `-- AM2_MOM6i_1deg
> |-- coupled_AM2_LM3_SIS2
> |   |-- AM2_SIS2B_MOM6i_1deg
> |   `-- AM2_SIS2_MOM6i_1deg
> |-- ice_ocean_SIS
> |   |-- Amery
> |   |-- *
> |   `-- OM4_025
> |-- ice_ocean_SIS2
> |   |-- Baltic
> |   |-- *
> |   `-- SIS2_icebergs
> |-- ocean_only
> |   |-- DOME
> |   |-- *
> |   `-- torus_advection_test
> |-- src
> |   |-- FMS
> |   |-- MOM6
> |   `-- SIS2
> `-- tools
>     |-- analysis
>     |-- matlab
>     `-- python
> ```

Next see [[Obtaining other components for coupled models]], [[Obtaining INPUT data sets]] or [[Compiling MOM6 in ocean-only mode]].
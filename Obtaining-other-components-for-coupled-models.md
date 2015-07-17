# Obtaining other components for coupled models

Apology: _These instructions only apply to GFDL users who have access to the internal CVS/gitlab servers. The latest coupled model components are not yet available to external users._

To build and run coupled models you will need the source code for the other components in the coupled system. Some of these are only available from within the GFDL firewall. We place all of these packages under the `src/` directory within MOM6-examples; from the `MOM6-examples` directory execute the commands:
```
cd src
```
_All of the commands below take place in this `src/` directory_.

**Note** that for the CVS commands below you may need to add `your_username@` before the host name. For example when downloading SIS:
```
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P -d SIS ice_sis
```
becomes:
```
cvs -d :ext:your_username@cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P -d SIS ice_sis
```
The CVS server will not warn you if you have an incorrect username, you just won't be able to authenticate.

### Which components do I need?

Experiment group     | Components under src/
---------------------|----------------------
ocean_only/          | MOM6 FMS
ice_ocean_SIS/       | MOM6 SIS FMS atmos_null coupler land_null ice_param
ice_ocean_SIS2/      | MOM6 SIS2 FMS atmos_null coupler land_null ice_param
coupled_AM2_LM3_SIS  | MOM6 SIS FMS AM2 LM3 coupler ice_param
coupled_AM2_LM3_SIS2 | MOM6 SIS2 FMS AM2 LM3 coupler ice_param

## SIS

SIS is the original version of the GFDL B-grid sea-ice component. From within the `src/` directory:
```
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P -d SIS ice_sis
```

## LM2
LM2 is the land model used in CM2.1
```
mkdir -p LM2
(cd LM2; cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P land_lad land_param)
```

## LM3
LM3 is the land model used in ESM2M and ESM2G
```
mkdir -p LM3
(cd LM3; cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P land_lad2 land_param)
```
LM3 needs some preprocessing. The following expands CPP macros which otherwise causes compile-time errors for the gnu compiler:
```
find LM3/land_lad2 -type f -name \*.F90 -exec cpp -Duse_libMPI -Duse_netCDF -DSPMD -Duse_LARGEFILE -C -v -I ./shared/include -o '{}'.cpp {} \;
find LM3/land_lad2 -type f -name \*.F90.cpp -exec rename .F90.cpp .f90 {} \;
find LM3/land_lad2 -type f -name \*.F90 -exec rename .F90 .F90_preCPP {} \;
```

## AM2
AM2 is the lat-lon atmspheric model used in CM2.1, ESM2M and ESM2G
```
mkdir -p AM2
(cd AM2; cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P atmos_coupled atmos_fv_dynamics atmos_param_am3 atmos_shared)
rm -rf AM2/atmos_fv_dynamics/driver/solo
```

## coupler

coupler is needed for any configuration other than ocean-only. The version of coupler on GitHub is now included as a sub-module (ie. src/coupler is obtatined when you do a `git clone --recursive` for MOM6-examples). However, if you need to get a non-released/development version of coupler then do the following. From within the `src/` directory type:
```
git clone http://gitlab.gfdl.noaa.gov/fms/coupler.git
```
or, if you will be pushing back to the repository use:
```
git clone git@gitlab.gfdl.noaa.gov:fms/coupler.git
```

## atmos_null

atmos_null is a "dummy" set or modules that provide the atmosphere's APIs but do nothing. From within the `src/` directory:
```
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P atmos_null
cd atmos_null
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P atmos_param/diag_integral atmos_param/monin_obukhov
```
The first command should create an atoms_null directory inside the src directory. The second command creates an atmos_param within `src/atmos_null/`. 

## land_null

land_null is a "dummy" set or modules that provide the land's APIs but do nothing. From within the `src/` directory:
```
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P land_null
```

## iceparam

Iceparam is also needed to run a ocean-sea ice coupled model. From within the `src/` directory:
```
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r ulm -P ice_param
```

[[Back to Getting Started|Getting-started#downloading-additional-model-components]]

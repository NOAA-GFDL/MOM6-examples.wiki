# Setup a compiler environment

Use specific versions of compilers and libraries to obtain the same model solutions that are checked in for verification. We typically store the necessary commands in a file. For example, from just above the "build/" directory you just created type:
```
mkdir -p build/intel
cat << EOFA > build/intel/env
module unload PrgEnv-pgi
module unload PrgEnv-pathscale
module unload PrgEnv-intel
module unload PrgEnv-gnu
module unload PrgEnv-cray
module load PrgEnv-intel/4.0.46
module switch intel intel/12.0.5.220
module load netcdf/4.2.0
EOFA
```
This way you could simply type `source build/intel/env` if you wanted to load up the correct environment. We will use this in the steps below - no need to do it now. See [[Using different compilers on gaea]] to see how to use the gnu or pgi compilers instead.
# Setup compiler environment on _Gaea_

## Intel compiler

Use specific versions of compilers and libraries to obtain the same model solutions that are checked in for verification. We typically store the necessary commands in a file. For example, for the intel compiler (intel/15.0.2.164) on the __c3__ partition, in the "build/" directory type:
```
mkdir -p build/intel
cat << EOFA > build/intel/env
module unload PrgEnv-pgi
module unload PrgEnv-pathscale
module unload PrgEnv-intel
module unload PrgEnv-gnu
module unload PrgEnv-cray
module load PrgEnv-intel
module unload netcdf
module load cray-netcdf
EOFA
```
This way you could simply type `source build/intel/env` if you wanted to load up the correct environment.

Previously on the __c1__ node we used (intel/12.1.3.293):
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

## GNU compiler
The GNU compiler is more sensitive to code styles but has less useful debugging traceback. It is also the fastest to compile although the executables are often not as well optimized as other compilers. To use gnu do:
```
mkdir -p build/gnu
cat << EOFA > build/gnu/env
module unload PrgEnv-pgi
module unload PrgEnv-pathscale
module unload PrgEnv-intel
module unload PrgEnv-gnu
module unload PrgEnv-cray
module load gcc/4.9.3
module load PrgEnv-gnu
module unload netcdf
module load cray-netcdf
EOFA
```
Then simply type
```
source build/gnu/env
```
to load up environment.

Previously on the __c1__ node we used (gcc/4.7.0):
```
mkdir -p build/gnu
cat << EOFA > build/gnu/env
module unload PrgEnv-pgi
module unload PrgEnv-pathscale
module unload PrgEnv-intel
module unload PrgEnv-gnu
module unload PrgEnv-cray
module load PrgEnv-gnu
module load netcdf/4.2.0
EOFA
```

## PGI compiler
The PGI compiler (pgi/15.3.0) is slow to compile but we use it because it seems more sensitive to uninitialized data:
```
mkdir -p build/pgi
cat << EOFA > build/pgi/env
module unload PrgEnv-pgi
module unload PrgEnv-pathscale
module unload PrgEnv-intel
module unload PrgEnv-gnu
module unload PrgEnv-cray
module load PrgEnv-pgi
module unload netcdf
module load cray-netcdf
EOFA
```

Then type
```
source build/pgi/env
```
to load up environment.

On __c1__ we previously used (pgi/12.5.0):
```
mkdir -p build/pgi
cat << EOFA > build/pgi/env
module unload PrgEnv-pgi
module unload PrgEnv-pathscale
module unload PrgEnv-intel
module unload PrgEnv-gnu
module unload PrgEnv-cray
module load PrgEnv-pgi
module load netcdf/4.2.0
EOFA
```

[[Back to Getting Started|Getting-started#setting-up-the-compile-environment]]

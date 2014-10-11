# Using different compilers on _gaea_
This instructions complement those given for [[Compiling MOM6 in ocean only mode]] that use the intel compiler. To use gnu or pgi, in those instructions replace "intel" with "gnu" or "pgi" after the following steps.

## gnu compiler
The gnu compiler is more sensitive to code styles but has less useful debugging traceback. It is also the fastest to compile although the executables are often not as well optimized as other compilers. To use gnu do:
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
This way you can simply type
```
source build/gnu/env
```
to load up the correct environment.

## PGI compiler
The PGI compiler is slow to compile but we use it because it seems more sensitive to unitialized data:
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
This way you can simply type
```
source build/pgi/env
```
to load up the correct environment.
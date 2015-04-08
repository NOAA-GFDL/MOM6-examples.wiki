# Compiling MOM6 in ocean-only mode

See [[Set up a compiler environment]] before proceeding. These instructions assume you setup the file `build/intel/end`.

## Compile the FMS shared code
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

## Compiling the MOM6 source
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

Now that you have an ocean-only executable see [[Running a model]].

***

#### Comments

Under "Compiling the MOM6 source", the command `-p 'MOM6 -L../../shared/repro -lfms'` bit is a work around: the templates do IGNORE environment variables and mkmf does not provide command line link-path options. We will ask for an enhancement to fix this issue in the future. The work around happens to work but creates an _oddly_ constructed target in the Makefile.

Similarly, passing `-I ../../shared/repro` via the `-o` option to mkmf is making sure that the modules files associated with libfms.a can be found.

Again, to compile in debug mode, change "repro" to "debug" in every place above.
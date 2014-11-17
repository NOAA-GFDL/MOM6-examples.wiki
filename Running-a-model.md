# Running a model
The means by which you run a compiled executable depends on the particular platform you are on.

## Working on gaea
On _gaea_ you will be logged into a front-end node on which you compiled. The model executable can only execute in parallel on the compute nodes. The executable is loaded on to the compute nodes with the `aprun` command which is invoked from a batch node. Job scripts (batch scripts) run on the batch nodes and are normally  submitted from the front-end nodes. In brief:
* Front-end nodes - can see `/home` and `/lustre/f1`. Use for editing, compiling and submitting jobs.
* Batch nodes - can see `/home` and `/lustre/f1`. Use for launching the executable with `aprun`. 
* Compute nodes - can only see `/lustre/f1`.

To run the model interactively you can obtain an interactive session on a batch node with (for example):
```
msub -I -lsize=32,walltime=01:00:00
```
Although this shell can see /home the executable will not be able to. Therefore the directory in which you run `aprun` should be on `/lustre/f1`, which is why we suggest working on the /lustre file-system when setting up MOM6.

To run the double-gyre test with 8 PEs, `cd` to the double_gyre directory and launch the executable:
```
cd ocean_only/double_gyre/
mkdir -p RESTART
aprun -n 8 ../../build/intel/ocean_only/repro/MOM6
```
The `mkdir -p RESTART` is needed so that the model can write out a restart state at the end of the test.

## When the test completes
You'll get some output (and/or a netcdf HDF5 error that will indicate that you did not create the `RESTART/` folder above) in the directory from which you ran``aprun` (i.e. in `MOM6-examples/ocean_only/double_gyre/` for the above example).

We define the test in terms of the contents of the file `timestats`.
```
diff timestats timestats.intel
```
Note: if the `timestats` files differ, try removing the `Depth_list.nc` file and ensure that you ran the initial test with 8 processors (i.e -np 8).

To look at netCDF output, you might need to combine the netcdf files, if you ran on more than one processor. To combine the netCDF files, do the following:
```
module load fre
mppnccombine fname.nc
```
where "fname" is the root for the files to be combined.

See [[Running and changing the "benchmark" test]] for another example of running an ocean-only model and how to change the configuration.

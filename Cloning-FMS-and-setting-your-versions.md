# Cloning FMS and setting your versions

If you used the `--recursive` route for cloning MOM6-examples then you should be all set and can skip this step. However, if you cloned the SIS2 and MOM6 from forks, or by hand, then you need to both i) clone the FMS code and ii) checkout the correct versions of SIS2 and MOM6. We will do this in one step with
```csh
git submodule init
git submodule update
```
The first line has probably been effected already but does no harm. The second line will clone any missing sub-modules and checkout the correct versions of each.

Why doesn't "FMS" appear in any of the commands? `git submodule update` updates all sub-modules. `git submodule update src/FMS` can be used to update just the FMS sub-module.

Next you should see [[Obtaining make templates from FRE]] or return to [[Installing MOM6 and SIS2]].
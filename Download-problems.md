
#### Comment
By way of explanation, the above one line "recursive clone" is equivalent to the follow steps:
```
git clone git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
cd MOM6-examples
git submodule init
git submodule update
```
where the last line in turn is equivalent to
```
git submodule update src/FMS
git submodule update src/MOM6
git submodule update src/SIS2
git submodule update tools/matlab/gtools
git submodule update tools/python/025gridGeneration/MIDAS
```
Knowing this, you can avoid downloading various of the submodules. For instance, you could just clone MOM6-examples and none of the submodules by stopping before the ```git submodule init```.



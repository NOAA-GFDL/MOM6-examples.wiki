Use these instructions to clone all MOM6 related repositories when you do **NOT** have a GitHub account
```bash
git clone https://github.com/NOAA-GFDL/MOM6-examples.git MOM6-examples
cd MOM6-examples/src/
git clone --recursive https://github.com/NOAA-GFDL/MOM6.git
git clone https://github.com/NOAA-GFDL/FMS.git
git clone https://github.com/NOAA-GFDL/SIS2.git
git clone https://github.com/NOAA-GFDL/coupler.git
git clone https://github.com/NOAA-GFDL/icebergs.git
git clone https://github.com/NOAA-GFDL/land_null.git
git clone https://github.com/NOAA-GFDL/atmos_null.git
```

The above will fully populate a directory `MOM-examples/` which was named via the last argument in the first line - you are free to use a different name but be sure to adjust the second line accordingly.

We need to checkout the correct versions of the sub-modules:
```bash
cd MOM6-examples/
git submodule init
git submodule update
```

Finally, you need `mkmf`:
```bash
cd MOM6-examples/
mkdir build
cd build
git clone https://github.com/NOAA-GFDL/mkmf.git
```

## Comment

The reason we use a non-recursive clone of MOM-examples when using the "https" protocol is that the URL of each sub-module is recorded in the file `MOM6-examples/.gitmodules` using the ssh protocol. Even though cloning MOM6-examples using https would obtain the direct contents of `MOM6-examples` a recursive clone would immediately switch to the protocol used in the URL and if you have not setup your GitHub account the ssh protocol fails. Cloning each sub-module manually using the https protocol avoids this problem.
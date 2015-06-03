Use these instructions to clone all MOM6 related repositories when you do **NOT** have a GitHub account
```bash
git clone https://github.com/NOAA-GFDL/MOM6-examples.git MOM6-examples
(cd MOM6-examples/src; git clone --recursive https://github.com/NOAA-GFDL/MOM6.git)
(cd MOM6-examples/src; git clone https://github.com/NOAA-GFDL/FMS.git)
(cd MOM6-examples/src; git clone https://github.com/NOAA-GFDL/SIS2.git)
```
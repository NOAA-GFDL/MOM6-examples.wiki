# Obtaining make templates and tools
The Flexible Runtime Enbironment (FRE) provides the tools and make templates needed to compile MOM6 and other GFDL model components.

If you are on the _gaea_ platform, operating can reach the GFDL CVS server, then from the directory above `MOM6-examples` use:
```
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -r fre-commands-bronx-7 -P -d site fre/fre-commands/site
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -r fre-commands-bronx-7 -P -d bin bin-pub
```
Otherwise, you can download and unpack a tarball of these tools:
```
wget ftp.gfdl.noaa.gov:/pub/aja/FRE_bin+site_bronx-7.tgz
tar vxf FRE_bin+site_bronx-7.tgz
```
Using either method, issuing an `ls` will show you this:
```
% ls
bin  MOM6-examples  site
```
Next see [[Compiling MOM6 in ocean-only mode]]
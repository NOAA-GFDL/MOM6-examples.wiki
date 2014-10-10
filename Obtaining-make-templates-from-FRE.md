# Obtaining make templates and tools
The Flexible Runtime Enbironment (FRE) provides the tools and make templates needed to compile MOM6 and other GFDL model components.

If you are on the _gaea_ platform, operating can reach the GFDL CVS server, then use:
```
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r fre-commands-bronx-7 -P -d site fre/fre-commands/site
cvs -d :ext:cvs.princeton.rdhpcs.noaa.gov:/home/fms/cvs co -kk -r fre-commands-bronx-7 -P -d bin bin-pub
```

Otherwise, __TBD__: Need to provide tar ball for those outside of the firewall.

Next see [[Compiling MOM6 in ocean-only mode]]
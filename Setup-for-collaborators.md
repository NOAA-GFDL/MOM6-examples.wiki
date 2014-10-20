__THIS PAGE IS IN DRAFT__

# Setup for collaborators

Only the core-developers have direct write-access to the CommerceGov/NOAA-GFDL-* repositories. However, GitHub provides the means for anyone to collaborate on code, grab their own copies and manage their own versions using "forks". A GitHub "fork" makes a complete copy of a repository at that instant in time; the entire history up to the moment of forking is copied. The fork is under the control of the fork creator who can use that repository to store their own branches. Those branches can be shared back to the original repository or to anyone else.

###### Typical setups for forks:
* Fork of just MOM6_examples - useful for keeping your own experiment configurations and analysis tools.
  - The sub-modules automatically point back to the original repositories.
* Fork of just MOM6 - for keeping your own coffee mods.
  - Setting this up requires a set-url step.
* Fork of both - you want to do it all and be free.
  - Likewise this needs an extra step.

### Create a fork of MOM6-examples:

On the [NOAA-GFDL-MOM6-examples](https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples) GitHub page click on "Fork" at the top-right. Once the fork is created, you be taken to the GitHub page for your forked repository. There you will see on the right-hand side a clone URL box (either SSH or HTTPS) whic his a new URL with which you should clone your repository. For example if the new URL is
> git@github.com:jane_smith/NOAA-GFDL-MOM6.git
then you can clone your repository with
```
git clone --recursive git@github.com:jane_smith/NOAA-GFDL-MOM6-examples.git MOM6-examples
```

Note that the `--recursive` should be used here only if you are __NOT wanting to use your own fork of the sub-modules `src/MOM6/` or `src/SIS2/`__. If you intend to use a fork of MOM6 (or SIS2) AND MOM6-examples, then you do:
```
git clone git@github.com:jane_smith/NOAA-GFDL-MOM6-examples.git MOM6-examples
cd MOM6-examples
git submodule init
```

### Create a fork of MOM6 (or SIS2)
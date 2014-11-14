# Installation of MOM6 and SIS2 for collaborators and end-users

These instructions apply to users outside of the GFDL environment. Installation involves up to three main steps, depending on intended end-use. The simplest use-case requires a simple clone without making forks of your own on GitHub. There are several [[Setups for collaborators]] you might consider. The decision tree below should help you navigate the process of installation for all likely setups.

These instructions have been tested with `git --version`` 1.7.10.4. Make sure your [[git configuration and environment]] are correct for working on GitHub.

## A. Clone MOM6-examples

This step clones the NOAA-GFDL-MOM6-examples repository (MOM6-examples for short) which both i) contains various example configurations and ii) has links (sub-modules) to specific versions of MOM6 and SIS2 for a given version of MOM6-examples.

**Do you want to be able to upload your own variants on MOM6-examples to GitHub, either for your own purposes or to share?** This might include your own changes to existing examples, such as changed parameter or diagnostics lists, or completely new examples.

1. **No**. Do you want to be able to upload you own code modifications for MOM6 or SIS2?

  1. **No** - then you can simply clone the master MOM6-examples repository, and everything else, with

    ```
    git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
    ```
    You can now skip to [[Obtaining make templates from FRE]].

  1. **Yes** - then you need to clone the master MOM6-exmaples repository but install the sub-modules by hand

    ```
    git clone git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
    ```
    Now go to step B.

1. **Yes**. Then you should fork you own copy of NOAA-GFDL-MOM6-examples on GitHub. After forking, you will have your own repository on GitHub. The URL for the following two options contains your GitHub name that you should substitute in the commands.

  Do you want to be able to upload you own code modifications for MOM6 or SIS2?

  1. **No** - then you can clone your forked MOM6-examples repository, keeping everything else pointing to the respective master repositories, with

    ```
    git clone --recursive git@github.com:<YourGitHubName>/NOAA-GFDL-MOM6-examples.git MOM6-examples
    ```
    You can now skip to [[Obtaining make templates from FRE]].
  1. **Yes** - - then should clone the master MOM6-exmaples repository but install the sub-modules by hand

    ```
    git clone git@github.com:<YourGitHubName>/NOAA-GFDL-MOM6-examples.git MOM6-examples
    ```
    Now go to step B.

## B1. Clone MOM6

If you used option A.1.i or A.2.i (that used the `--recursive flag`) then you ___should not need to do this step___ - you should already have the MOM6 code (as well as SIS2 and FMS). If you do not see source code under `MOM6-examples/src/MOM6/` then you do need clone MOM6.

This step explicitly clones a NOAA-GFDL-MOM6 repository (MOM6 for short) which contains the MOM6 source code. It also has a sub-module that points to the public package CVmix and so should be cloned recursively.

Question: **Do you want to be able to upload your own MOM6 code modifications to GitHub, either for your own purposes or to share?**

1. **No**. You can either do nothing until step C (which will clone MOM6 for you) or you can clone it with

    ```
    cd MOM6-examples/
    git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6.git src/MOM6
    ```
1. **Yes**. Then you should fork you own copy of NOAA-GFDL-MOM6 on GitHub.

    After forking you can then clone your forked MOM6 repository with

    ```
    cd MOM6-examples/
    git clone --recursive git@github.com:<YourGitHubName>/NOAA-GFDL-MOM6.git src/MOM6
    ```
    If you have another MOM6 repository, you could also have used the appropriate URL instead.

## B2. Clone FMS

If you used option A.1.i or A.2.i (that used the `--recursive flag`) then you ___should not need to do this step___ - you should already have the FMS code (as well as MOM6 and SIS2). If you do not see source code under `MOM6-examples/src/FMS/` then you do need clone FMS.

This step clones the NOAA-GFDL-FMS repository (FMS for short) which contains the "shared" FMS source code. You could use a different URL if you have access to other FMS repositories. You could also skip this step and let step C clone FMS for you.
```
cd MOM6-examples/
git clone git@github.com:CommerceGov/NOAA-GFDL-FMS.git src/FMS
```

## B3. Clone SIS2

If you used option A.1.i or A.2.i (that used the `--recursive flag`) then you ___should not need to do this step___ - you should already have the SIS2 code (as well as MOM6 and FMS). If you do not see source code under `MOM6-examples/src/SIS2/` then you do need clone SIS2 _if_ you plan to build coupled models. SIS2 is __not__ needed for ocean-only experiments.

This step clones the NOAA-GFDL-SIS2 repository (SIS2 for short) which contains the SIS2 source code.

```
cd MOM6-examples/
git clone git@github.com:CommerceGov/NOAA-GFDL-SIS2.git src/SIS2
```

## C. Initialize and update the sub-modules

Each of steps B1, B2 and B3 cloned a repository but checked out the latest version on a default branch. We now will make sure that the correct version of the sub-module is checked out.
```
git submodule init
git submodule update
```
The first command might report the sub-modules being registered with a different URL than you specified above (e.g. if you used your own URL) but if you `cd src/MOM6; git remote -v` you will see that it actually is pointing to your URL. The directories `src/MOM6` and `src/FMS` (and optionally `src/SIS2`) should now be populated with source code.

You now need to see [[Obtaining make templates from FRE]].
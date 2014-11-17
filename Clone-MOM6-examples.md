# Clone MOM6-examples

This step clones the NOAA-GFDL-MOM6-examples repository (MOM6-examples for short) which contains various example configurations and has links to specific versions of sub-modules, namely FMS, MOM6 and SIS2.

Be sure that `git` is setup and that you can "talk" to GitHub. See [[git configuration and environment]] for details.

Depending on whether you have write access to the CommerceGov repositories on GitHub or not, and depending on whether you want to be able to push your own commits to GitHub, you should follow one of these two paths:

1. **If you have write access to CommerceGov/NOAA-GFDL-MOM6-examples OR you do not want to upload your own changes to MOM6-examples** then you can simply clone the master MOM6-examples repository. This applies to most GFDL/MOM6 developers.
  ```
  git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
  ```
  The `MOM6-examples` at the end of the above line is the name of the directory that will be created - you can change this to whatever you like.

1. **If you do NOT have write access to CommerceGov/NOAA-GFDL-MOM6-examples and do want to version control your own changes to MOM6-examples** then you should fork your own copy of NOAA-GFDL-MOM6-examples and clone that repository. This applies to most non-GFDL developers and users.

  1. Click on "Fork" (near the top-right) of this [link to NOAA-GFDL-MOM6-examples on GitHub](https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples), select your GitHub account.
  2. GitHub will take you to your own fork which will be at a different URL of the form `https://github.com/<your_github_account_here>/NOAA-GFDL-MOM6-examples`. On the right side, you will see either "HTTPS clone URL" or "SSH clone URL". Select "SSH" and then copy the URL.
  3. Clone your own version of MOM6-examples using
  ```
  git clone --recursive git@github.com:<your_github_account_here>/NOAA-GFDL-MOM6-examples.git MOM6-examples
  ```

_That's it!_ You should now have MOM6 and SIS2 and all the configuration data for numerous examples.

From here on, all commands will take place within the `MOM6-examples` directory you just created (or the name you chose instead of `MOM6-examples`).

Depending on the privileges of your GitHub account, you might need to adjust the setup for the MOM6 and SIS2 sub-modules which is handled in the next step.

Next see [[Forking MOM6]].

***
### Common error messages

**Repository not found** for `src/SIS2`. This means you are not in the SIS2 readers list. If you are not planning to use SIS2 (sea-ice model) then you can ignore this error. Otherwise contact us to be added to the access list.



***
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

#### Tip
Turn on "colors" in git for with:
```
git config --global color.ui true
```
Choose `tkdiff` for difftool and avoid prompts:
```
git config --global diff.tool tkdiff
git config --global difftool.prompt false
```

Next see [[Forking MOM6]].

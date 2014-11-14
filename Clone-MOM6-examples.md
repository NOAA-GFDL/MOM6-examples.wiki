# Clone MOM6-examples

This step clones the NOAA-GFDL-MOM6-examples repository (MOM6-examples for short) which contains various example configurations and has links to specific versions of sub-modules, namely FMS, MOM6 and SIS2.

Depending on whether you have write access to the CommerceGov repositories on GitHub or not, and depending on whether you want to be able to push your own commits to GitHub, you should follow one of these two paths:

1. **If you have write access to CommerceGov/NOAA-GFDL-MOM6-examples OR you do not want to upload you own changes to MOM6-examples** then you can simply clone the master MOM6-examples repository. This applies to most GFDL/MOM6 developers.
  ```
  git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
  ```
  The `MOM6-examples` at the end of the above line is the name of the directory that will be created - you can change this to whatever you like.

1. **If you do NOT have write access to CommerceGov/NOAA-GFDL-MOM6-examples and want to version your own changes to MOM6-examples** then you should fork your own copy of NOAA-GFDL-MOM6-examples and clone that repository.

  1. Click on "Fork" (near the top-right) of this [link to NOAA-GFDL-MOM6-examples on GitHub](https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples), select your GitHub account.
  2. GitHub will take you to your own fork which will be at a different URL of the form `https://github.com/<your_github_account_here>/NOAA-GFDL-MOM6-examples`. On the right side, you will see either "HTTPS clone URL" or "SSH clone URL". Select "SSH" and then copy the URL.
  3. Clone your own version of MOM6-examples using
  ```
  git clone --recursive git@github.com:<your_github_account_here>/NOAA-GFDL-MOM6-examples.git MOM6-examples
  ```

From here on, all commands will take place within the `MOM6-examples` directory you just created (or the name you chose instead of `MOM6-examples`).

You can now skip to [[Fork and clone MOM6]].

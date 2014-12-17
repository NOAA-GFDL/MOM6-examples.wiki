# Forking MOM6

When you cloned `MOM6-examples` in the [previous step](Clone MOM6-examples) you also obtained a copy of the MOM6 source code repository under `src/MOM6`. To see that
> ```
> gaea:.../tmp/> cd MOM6-examples
> gaea:.../tmp/MOM6-examples> cd src/MOM6
> gaea:.../tmp/MOM6-examples/src/MOM6> ls
> config_src/  LICENSE.md  pkg/  README.md  src/
> gaea:.../tmp/MOM6-examples/src/MOM6> git remote -v
> origin	git@github.com:CommerceGov/NOAA-GFDL-MOM6.git (fetch)
> origin	git@github.com:CommerceGov/NOAA-GFDL-MOM6.git (push)
> ```

The last line shows that the "upstream" repository on GitHub is the master repository belonging to "CommerceGov".

If you do **NOT** have write access to the CommerceGov repositories and you want to be able to push your own changes to MOM6 source code up to GitHub then you should fork the NOAA-GFDL-MOM6 repository on GitHub with the following steps.

1. Click on "Fork" (near the top-right) of this [link to NOAA-GFDL-MOM6 on GitHub](https://github.com/CommerceGov/NOAA-GFDL-MOM6), select your GitHub account.
2. GitHub will take you to your own fork which will be at a different URL of the form `https://github.com/<your_github_account_here>/NOAA-GFDL-MOM6`. On the right side, you will see either "HTTPS clone URL" or "SSH clone URL". Select "SSH" and then copy the URL.
3. Now we will point the clone to your own version of MOM6 using

  ```
  cd src/MOM6
  git remote set-url origin git@github.com:<your_github_account_here>/NOAA-GFDL-MOM6.git
  ```
4. In order to sync your fork with the latest version of the master repository you can add a second remote with

  ```
  git remote add gfdl git@github.com:CommerceGov/NOAA-GFDL-MOM6.git
  ```

You should now see [[Forking SIS2]].
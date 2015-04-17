# How to Contribute

MOM6 is an open source project. This means that it relies on a global community of users and developers to maintain and improve the model. It is licenced under the [[GPLv3|https://www.gnu.org/licenses/quick-guide-gplv3.html]]. If you use MOM6 and find anything that needs fixing, or make changes that you think could be useful to others, please contribute to the source code.

MOM6 uses [[Github|https://github.com]] to manage collaboration. If you are not familiar with GitHub, don't worry, there's lots of excellent documentation out there. For example these [[guides|https://guides.github.com/]], in particular contributing to an open source project is explained [[here|https://guides.github.com/activities/contributing-to-open-source/]]. Please read through this before continuing, it will make it a lot easier to understand the terminology.

## How to update this wiki

TBC.

## Understanding the repository layout

![MOM6 repository relationships](images/MOM6_repository_relationships.png)

The versions of source code that correspond to the versions of experiment configurations and regression tests is recorded via the git-hash of the MOM6 and SIS2 submodules. When you clone NOAA-GFDL-MOM6-examples, the appropriate version of MOM6 and SIS2 is known by git.

### Why separate repositories

When the repository only had MOM6-related code and configurations everything worked hunky-dory. But since the configurations and regression tests for SIS2 have appeared we had a version consistency problem between SIS2 source and the regressions. Further, we know there will be more break up of components coming down the line so we've opted for a solution that will allow us to add more components in the future.

Advantages:
* Versioning of configurations, answers and model source.
* Commits and branches affecting just source code are limited to the source code repositories.
* Commits affecting just configurations are limited to the MOM6-examples repository.
* Deployment of a specific set of configurations is ensured to have a specific version of source codes.
* Leads to smaller individual repositories so you do not have to download everything at once.

Disadvantages:
* If you need a branch that changes both source code and configuration/regressions then you now need to create a branch in each repository.
* It *is* more complicated than a single mega-repository ... until you get used to it.


## Setting up your code repositories

### Collaborators

Only the core-developers have direct write-access to the CommerceGov/NOAA-GFDL-* repositories. However, GitHub provides the means for anyone to collaborate on code, grab their own copies and manage their own versions using "forks".

#### Typical setups:
* No GitHub forks
  - Most frequent for end-users who just want a particular (fixed) version of everything.
  - You can keep local modifications (using `git`) but sharing your modifications is inconvenient.
* Fork of just MOM6-examples
  - Useful for storing and sharing your own experiment configurations and analysis tools.
  - The sub-modules for source code automatically point back to the original repositories.
* Fork of just MOM6
  - For storing and sharing your own code modifications to the ocean model.
* Fork of both MOM6-examples and MOM6
  - For storing and sharing your own code modifications to the ocean model and your variants on experiments.
  - Most likely setup if you will be doing any ocean-model development (code or experiment).
* Fork of both MOM6-examples and SIS2
  - For storing and sharing your own code modifications to the sea-ice model and your variants on experiments.
  - Most likely setup if you will be doing sea-ice model development (code or experiment).
* Forks of all the above
  - You want to do it all - go for it!

Any of these setups is possible (and more). The instructions in [[Installing MOM6 and SIS2]] covers most of the above setups.

### About GitHub forks

- A GitHub "fork" makes a complete copy of a repository at that instant in time; the entire history up to the moment of forking is copied.
- The fork is under the control of the fork creator (you).
- The fork creator can use that repository to store their own branches.
  - Those branches can be shared back to the original repository or to anyone else.
- Forks can be short-loved or permanent.
- Forks can be kept in sync with the parent repository (e.g. https://help.github.com/articles/fork-a-repo/).
  - Syncing is manual, not automatic.
- You can treat a fork like a branch. It is really much much more than a branch but but you _can_ treat as one.
- You can think of a fork as a "multi-branch", where you branch of every existing branch. (However, at this point it is best not to think to deeply.).




If you do **NOT** have write access to the CommerceGov repositories and you want to be able to push your own changes to MOM6-examples (or MOM6, SIS2, FMS) source code up to GitHub then you'll need to fork one or more NOAA-GFDL-MOM6-* repositories. For example, if you want to make changes to MOM6-examples, then take the following steps.

1. Click on "Fork" (near the top-right) of this [link to NOAA-GFDL-MOM6-examples on GitHub](https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples), select your GitHub account.
2. GitHub will take you to your own fork which will be at a different URL of the form `https://github.com/<your_github_account_here>/NOAA-GFDL-MOM6-examples`. On the right side, you will see either "HTTPS clone URL" or "SSH clone URL". Select "SSH" and then copy the URL.
3. Use the URL from above to clone your forked repository with

  ```
  git clone --recursive git@github.com:<your_github_account_here>/NOAA-GFDL-MOM6-examples.git MOM6-examples
  ```

  This will give you a copy of all the MOM6-examples submodules such as MOM6, SIS2, FMS etc. To see this:
  > ```
  > $ cd MOM6-examples/src/MOM6
  > $ ls
  > config_src/  LICENSE.md  pkg/  README.md  src/
  > $ git remote -v
  > origin    git@github.com:CommerceGov/NOAA-GFDL-MOM6.git (fetch)
  > origin    git@github.com:CommerceGov/NOAA-GFDL-MOM6.git (push)
  > ```

4. You will now have a local copy of your own fork of the MOM6-examples repository. However the MOM6, SIS2 and FMS sub-modules still point to the CommerceGov versions (as seen above). If you wish to make changes to any of these then you'll have to fork those also. And Once this is done setup a link to them within MOM6-examples using

  ```
  cd src/MOM6
  git remote set-url origin git@github.com:<your_github_account_here>/NOAA-GFDL-MOM6.git
  ```

  Then update with:

  ```
  git checkout master
  git pull
  ```

5. If you didn't use the --recursive route for cloning MOM-examples (as above), you can get the submodels in a separate step with:

```
git submodule init
git submodule update
```

The first line has probably been effected already but does no harm. The second line will clone any missing sub-modules and checkout the correct versions of each.

`git submodule update` updates all sub-modules. `git submodule update src/FMS` can be used to update just the FMS sub-module, for example.

### NOAA employees and contractors

If you have write access to the CommerceGov/NOAA-GFDL-* repositories then simply:
```
git clone --recursive git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git MOM6-examples
```
When you do this, the sub-modules under MOM-examples will be in detached states pointing to a specific version for each sub-module. This is __important and powerful__; these particular versions on MOM6 and SIS2 are what were used to obtain the regression tests in MOM6-examples. It means whenever an end-user clones the repository (or updates) they automatically get the correct version of each sub-module.

However, as a developer you will probably want to edit code in the sub-modules and since the sub-modules have specific versions checked out, you will need to checkout a branch instead. Type:
```
(cd src/MOM6; git checkout dev/master)
(cd src/SIS2; git checkout dev/master)
```
Under most circumstances, a `git status` in MOM6-examples will reveal that nothing appears to have changed. That is because the HEAD of dev/master on all repositories are in sync and consistent with those recorded in MOM6-examples. If you ever issue a `git submodule update` then the submodule(s) will be reset to the appropriate detached state.

### Further explanation
By way of explanation, the "recursive clone" in the previous sections is equivalent to the follow steps:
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

#### Syncing a fork with the CommerceGov repositories

Imagine that some changes are made to the main (upstream) CommerceGov repository that you would like to incorporate into your fork. You can do this, for example, with MOM-examples:

  ```
  git remote add upstream git@github.com:CommerceGov/NOAA-GFDL-MOM6-examples.git
  git fetch upstream
  git merge upstream/dev/master
  ```

#### Syncing a fork with the master

These instructions assume that you are working from a fork of the master repositories **AND** have your own commits on a branch (not on dev/master). We will assume you have forked/cloned the MOM6-examples repository.

Let's say you have commits on your own branch 'user/xyz/mybranch' and you've heard that the master repository has new commits that you really really need to use. We will blend, sync and merge in two steps.

1. Sync your dev/master with the parent dev/master
  ```csh
  git checkout dev/master
  git pull https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples.git dev/master
  git push
  ```
  This syncs dev/master on your fork of MOM6-examples with the CommerceGov repository.

2. Merge the new commits on dev/master into your branch
  ```csh
  git checkout user/xyz/mybranch
  git merge dev/master
  ```
  If you have any conflicts then you will need to resolve them my editing the affected files files, `git add` those files and then `git commit` to finalize the merge. Hopefully, if you sync frequently enough, conflicts will be few and far between.

  If you are happy with the merge then you can
  ```csh
  git push
  ```
  to push your branch up to GitHub for safe keeping.

In the above commands, you can replace `MOM6-examples` with `MOM6` to sync your forked repository of the MOM6 source code.


## Testing

#### Creating a pull request

Whether you are working on a branch or a fork, when you have code ready to submit to the core developers to merge onto dev/master you should make a "pull request". This is managed via the github website.

1. Navigate to your branch (either via the branch tab or the pull down menu in the commits tab).

2. Click the green icon, ![image alt text](images/compare_review_create.png), near the top left, with a mouse-over that reads "Compare, review, create pull request".

3. The next page shows you the change relative to where you start your branch on dev/master.

4. Click ![image alt text](images/create_pull_request.png).

5. Fill out a descriptive but succinct title

6. In the comment box, please summarize all the commits involved and explain or justify the code changes.

7. Then click ![image alt text](images/send_pull_request.png) and you are done.



# Developers Guide

This guide mainly was originally written for developers who have write access to the https://github.com/NOAA-GFDL repositories. However, the guide now applies for all developers and should be useful for anyone using or contributing to MOM6. Even core-developers now use Github forks for submitting their work.

## Contents

1. [Workspace setup](#workspace-setup)
1. [git status and fetch](#git-status-and-fetch)
1. [Your branch is behind and can be fast-forwarded - git pull](#your-branch-is-behind-and-can-be-fast-forwarded---git-pull)
1. [Creating a branch](#creating-a-branch)
1. [Your branch is ahead - git push](#your-branch-is-ahead---git-push)
1. [Your branch has diverged - git pull --rebase](#your-branch-has-diverged---git-pull---rebase)
1. [Sub-module has modified content](#sub-module-has-modified-content)
1. [Sub-module has new commits](#sub-module-has-new-commits)
1. [Useful git commands](#useful-git-commands)
1. [Commit procedure for MOM6 and MOM6-examples](#commit-procedure-for-mom6-and-mom6-examples)
1. [Debugging processor non-reproducibility issues](#debugging-processor-non-reproducibility-issues)
1. [Symmetric and tri-polar checking](#symmetric-and-tri-polar-checking)
1. [Concerning bitwise reproduction of simulations](#concerning-bitwise-reproduction-of-simulations)
1. [Policies](#policies)

***

### Workspace setup

Once you have downloaded all repositories using the instructions in "[[How to contribute]]" you will probably want to edit code in the sub-modules. Since sub-modules have specific versions checked out, you will need to checkout a branch instead. Type:

```
(cd src/MOM6; git checkout dev/gfdl)
(cd src/SIS2; git checkout dev/gfdl)
```
Sometimes, a `git status` in MOM6-examples will reveal that nothing appears to have changed. That is because the HEAD of dev/master on all repositories are in sync and consistent with those recorded in MOM6-examples. If you ever issue a `git submodule update` then the submodule(s) will be reset to the appropriate detached state.

Switching to dev/gfdl gets you to the latest version of code/configurations. You should not make changes on this branch but create a new branch here.

## Version control with git

There are many combinations of operations a developer might have to enact which in combination can be made more succinct than follows. Here, we have atomized some operations into self-contained steps from which a developer can build more sophisticated operations.

### git status and fetch

`git status` is your friend. It tells you everything you should know. Because of the use of sub-modules `git status` might show statuses that are not covered in most `git` tutorials and documentation.

After a recent clone of MOM6-examples a `git status` within the MOM6-examples directory will reveal
```
~/MOM6-examples$ git status
# On branch dev/gfdl
nothing to commit (working directory clean)
```
which means everything is OK.

`git fetch` will check with the `origin`, in this case GitHub, and find out what has changed on the server since you last synced. `git fetch` __does not change your currently checked-out files__. It will do no harm.

If you see no messages after `git fetch` then you were already up to date. Often you will something like this:
```
~/MOM6-examples$ git fetch
remote: Counting objects: 206, done.
remote: Compressing objects: 100% (121/121), done.
remote: Total 206 (delta 101), reused 116 (delta 83)
Receiving objects: 100% (206/206), 188.26 KiB | 0 bytes/s, done.
Resolving deltas: 100% (101/101), done.
From github.com:NOAA-GFDL/MOM6
   9e328e9..50fe6e4  dev/gfdl-> origin/dev/gfdl
```
which means there are new commits on the server. A subsequent `git status` will show:
```
On branch dev/gfdl
Your branch is behind 'origin/dev/master' by 20 commits, and can be fast-forwarded.
  (use "git pull" to update your local branch)

nothing to commit, working directory clean
```
Wow - someone has been busy!

### Your branch is behind and can be fast forwarded - git pull

After a `git fetch`, when `git status` shows:
```
# On branch dev/gfdl
# Your branch is behind 'origin/dev/gfdl' by 1 commit, and can be fast-forward
```
then you can "pull" in changes from GitHub without fear of [code] conflicts with your current working directory. Issue `git pull`, for example:
```
~/MOM6-examples$ git pull
Updating e7b8b46..fa7e377
Fast-forward
 README.md |    4 ++--
 1 file changed, 2 insertions(+), 2 deletions(-)
```

### Creating a branch

When you are making code or configuration changes it is best practice to do so on a well named branch. This helps you organizes your development. If you update dev/gfdl directly, your history will be out of sync with the main repository - perhaps irrevocably unless you are a git guru.

To create your new branch:
```
git checkout dev/gfdl
git branch my-feature-branch-name
git checkout my-feature-branch-name
```
where `my-feature-branch-name` is a descriptive branch name. Notice that the first step was to checkout `dev/gfdl`. This ensures the branch originates from `dev/gfdl` which is a generally good idea although there are occasions where you might branch from another branch.

Without the second checkout, the current working directory would still show `dev/gfdl`. The `git branch` creates the branch but does not move you on to it.

At a later stage, if you want to share your branch, you will need to push your branch upstream to GitHub with
```
git push origin my-feature-branch-name
```
Thereafter, when you are on your branch, a simple `git push` will push to the correct remote branch.

#### When and where to branch

MOM6-examples, MOM6 and SIS2 all have correspond master, dev/master and dev/gfdl branches. However, it is not necessary to create a feature branch in MOM6-examples for the corresponding MOM6 feature branch.
* If your explicit changes are only in `src/MOM6/` then make the branch within `src/MOM6/` and the [pull request for MOM6](https://github.com/NOAA-GFDL/MOM6/pulls).
  - if there are implied changes (e.g. changes answers or parameter documentation in MOM6-examples) then a branch in MOM6-examples is also needed only if the changes are not automatic (i.e. some manual changes to inputs are required). We will see those changes in MOM6-examples and apply the update there when we evaluate the MOM6 pull request.
* If your explicit changes are only in `src/SIS2/` then make the branch within `src/SIS2/` and the [pull request for SIS2](https://github.com/NOAA-GFDL/SIS2/pulls).
* If your explicit changes are only in `MOM6-examples/` (e.g. in `tools/` or `ocean_only/`) then make the branch within `MOM6-examples/` and the [pull request for MOM6-examples](https://github.com/NOAA-GFDL/MOM6/pulls).
* If you have explicit change in both `MOM6-examples/` and `src/MOM6` (or other sub-module) then we need the same branch made in both. This is the only circumstance where two pull requests would be needed - this is uncommon.


### Your branch is ahead - git push

After making and committing code changes a `git status` will show
> ```
> ~/MOM6-examples/src/MOM6$ git status
> # On branch my-feature-branch
> # Your branch is ahead of 'origin/my-feature-branch' by 1 commit.
> ```
If this is the case, then do a `git push`:
> ```
> % git push
> Counting objects: 5, done.
> Delta compression using up to 64 threads.
> Compressing objects: 100% (3/3), done.
> Writing objects: 100% (3/3), 432 bytes | 0 bytes/s, done.
> Total 3 (delta 1), reused 0 (delta 0)
> To git@github.com:adcroft/MOM6.git
>    ae8b847..6a38fe6  my-feature-branch -> my-feature-branch
> ```
Now your commits are available for making a pull request.

### Your branch has diverged - git pull --rebase

This situation should not happen unless you are ill-advisedly editing a collaborative branch such as dev/gfdl. You could also encounter this if you work on your own branch from multiple locations (such as an HPC and laptop) making changes in both places at once.

After a `git fetch`, when `git status` shows
```
~/MOM6-examples$ git status
# On branch dev/gfdl
# Your branch and 'origin/dev/gfdl' have diverged,
# and have 3 and 2 different commit each, respectively.
```
then you have 3 commits to push but there are already 2 to "pull" which will stop you from being able to "push".

There are two ways forward. The first method results in merge-loops in the history. The second method often produces a linear-history (albeit with some commits in non-chronological order!).

#### `git pull` (always create a merge)

If you issue `git pull` this will merge your 3 commits with the servers 2 commits and create a new commit. If there are no conflicts you will be prompted with a commit message
> Merge branch 'dev/gfdl' of github.com:NOAA-GFDL/MOM6-examples into dev/gfdl

which you should leave unchanged and save. You can optionally add annotations for the merge (be sure to leave the second line blank).

If there are conflicts during the merge, you should resolve the conflicts and create commits following [[the commit procedure for MOM6 and MOM6-examples|Developers-guide#the-commit-procedure-for-MOM6-and-MOM6-examples]].

#### `git pull --rebase` (try to avoid a merge)

This method rewinds your own commits, advances through the commits from GitHub and then replays your commits after those from GitHub. Issue `git pull --rebase`, for example:
```
~/MOM6-examples$ git pull --rebase
First, rewinding head to replay your work on top of it...
Applying: Added new eddy parameterization
Applying: Fix problem with gnu compiler
```

If a conflict occurs you will see
```
~/MOM6-examples$ git pull --rebase
First, rewinding head to replay your work on top of it...
Applying: Creating conflict
Using index info to reconstruct a base tree...
Falling back to patching base and 3-way merge...
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Failed to merge in the changes.
Patch failed at 0001 Creating conflict

When you have resolved this problem run "git rebase --continue".
If you would prefer to skip this patch, instead run "git rebase --skip".
To check out the original branch and stop rebasing run "git rebase --abort".
```
You will need to either resolve the conflicts or "abort" and try a merge as shown above.

### Sub module has modified content

If a `git status` shows that MOM6 (or another sub-module) has "modified content" or "untracked content" then it means you have local edits in that directory, e.g.
> ```csh
> % git status
> # On branch dev/master
> # Changes not staged for commit:
> #   (use "git add/rm <file>..." to update what will be committed)
> #   (use "git checkout -- <file>..." to discard changes in working directory)
> #   (commit or discard the untracked or modified content in submodules)
> #
> #	modified:   src/MOM6 (modified content, untracked content)
> #
> no changes added to commit (use "git add" and/or "git commit -a")
> ```


### Sub module has new commits

There are two cases where a `git status` in MOM6-examples will show you that `src/MOM6` has "new commits" like this:
> ```
> > git status
> # On branch dev/gfdl
> # Changes not staged for commit:
> #   (use "git add/rm <file>..." to update what will be committed)
> #   (use "git checkout -- <file>..." to discard changes in working directory)
> #
> #	modified:   src/MOM6 (new commits)
> ```

Either you have added commits to MOM6 or there are new commits that MOM6-examples expects MOM6 to point too. Technically, the message means that the MOM6 commit registered in MOM6-examples is not the same as is currently checkout in the `src/MOM6/` directory.

**1)** If you added commits to MOM6, then simply "add, commit and push" `src/MOM6` as if it were a regular file. This will mean that new clones of MOM6-examples will use the newer version of MOM6:
```csh
git add src/MOM6
git commit
git push
```
It is important to push MOM6 first, otherwise a new clone of MOM6-examples will point to a non-existent commit of MOM6.

**2)** If the message appeared as a result of a `git pull` in `MOM6-examples/` then MOM6 needs to be updated. If you are in a developer mode you could just do
```csh
cd src/MOM6/
git pull
```
or as an end-user, in the `MOM6-examples/` directory do:
```csh
git submodule update src/MOM6
```
which will fetch and checkout the correct version of MOM6.

### Useful git commands

Here are a few git commands:
- `gitk fname` will pop various windows with history, comparisons, etc. 
- `git log` for logs of the changes made to the branch.
- `git diff MOM6` to see what files differ in submodule MOM6. 
- `git submodule update src/SIS2` to update just the submodule SIS2.  


### Commit procedure for MOM6 and MOM6 examples

This section illustrates how to make coordinate commits between two repositories, namely MOM6-examples and the sub-module MOM6. The same applies to the sub-module SIS2. This is a step needed when changes in MOM6 invoke changes in MOM6-examples and the merge process cannot be handled by the GitHub web interface.

The usual workflow for code development is:
  1. Develop and test code
  2. Commit code changes to MOM6
  3. Add new version of MOM6 and new output in MOM6-examples

#### 1. Develop and test code

  This typically involves editing source code, compiling with all compilers, running tests with all executables and checking answers.

  Rules for commiting to dev/gfdl are in section [Policies for dev/master](https://github.com/NOAA-GFDL/MOM6-examples/wiki/MOM6-repository-policies#policies-for-devmaster) but the highlights are:
  1. each commit compiles without errors using all sanctioned compilers.
  1. regression tests pass with all the sanctioned compilers.
  1. commits are logged following the commit logging guidelines.

#### 2. Commit code changes to MOM6

  Commit to the MOM6 first (or the relevant sub-module) so that the new commit hash of MOM6 can be recorded with any associated changes in MOM6-examples.
  ```
cd src/MOM6
git add file1 [file2] ...
git commit
git push
```
Should there be any updates on GitHub before the `git push` then the testing procedure in 1. should be revisited. The `git push` is not immediately necessary but it will be required before a `git push` of MOM6-examples so you might as well do "push MOM6" now. Besides, the longer you leave it, the more likely you'll have to update and merge.

#### 3. Add new version of MOM6 and new answers in MOM6-examples

If you `cd` up to MOM6-examples, a `git status` will now show that MOM6 has "(new commits)", e.g.:
> ```
> > git status
> # On branch dev/gfdl
> # Changes not staged for commit:
> #   (use "git add/rm <file>..." to update what will be committed)
> #   (use "git checkout -- <file>..." to discard changes in working directory)
> #
> #	modified:   ice_ocean_SIS/OM4_025/MOM_parameter_doc.all
> #	modified:   ice_ocean_SIS/OM4_025/MOM_parameter_doc.short
> #	modified:   src/MOM6 (new commits)
> ```

In this example, the new code we just pushed to MOM6 corrected a documentation typo and changed the documentations in OM4_025. The new output and new version of MOM6 should be committed together:
```
git add -u ice_ocean_SIS/OM4_025/MOM_parameter_doc.*
git add src/MOM6
git commit
git push
```

In the instance where the output did not change then a `git status` will show you that only `src/MOM6` (has new commits), i.e.:
> ```
> > git status
> # On branch dev/gfdl
> # Changes not staged for commit:
> #   (use "git add/rm <file>..." to update what will be committed)
> #   (use "git checkout -- <file>..." to discard changes in working directory)
> #
> #	modified:   src/MOM6 (new commits)
> ```

Simply adding and committing `src/MOM6` will mean MOM6-examples is using the latest version of MOM6:
```
git add src/MOM6
git commit
git push
```


## Debugging processor non-reproducibility issues

Answers should not change, to the bit, when changing processor counts or layouts.  Within the MOM6 code, there is a tool available to help resolve problems when answers do change (processor non-reproducibility). Namely, set the run-time flag DEBUG=True, in which case MOM6 will write out a series of checksums to std_err, along with informative messages about which fields are being checked. This output is independent of processor count, provided the solutions themselves are the same. So to debug a processor non-reproducibility issue, do two short runs with different PE counts (say, 32 and 31), and look for the first point in the code where the output differs. Grep through the code to see where the first differing call can be found.  This method thus helps to isolate where in the code the processor non-reproducibility issue occurs.

This method tends to generate a lot of output to std_err, so very short runs are advised. Also, unless you think the problem is in the barotropic solver, it is a good idea to set DEBUG_BT=False to reduce the number of messages.

There is more than one kind of chunk that will show up in the diffs. We are looking for things like:
```551,553c551,553
< u-point: c=   2363061 sw=   2357351 se=   2341484 nw=   2357077 ne=   2341213 
Before steps fluxes%taux
< v-point: c=   2359974 sw=   2251831 se=   2237217 nw=   2353558 ne=   2338274 
Before steps fluxes%tauy
< h-point: c=   2811287 Before steps fluxes%ustar
---
> u-point: c=   2363061 sw=   2327151 se=   2341484 nw=   2326875 ne=   2341213 
Before steps fluxes%taux
> v-point: c=   2359974 sw=   2325100 se=   2310009 nw=   2353558 ne=   2338274 
Before steps fluxes%tauy
> h-point: c=   2811355 Before steps fluxes%ustar
```
Here, taux and tauy have halo updates while ustar does not.

### Symmetric and tri-polar checking

There is a second type of test that we use for parallelization, which only works for a tripolar grid or symmetric memory with DEBUG=true. In these cases, the same field and location are calculated twice on different processors, and the model checks that these redundant values are identical. With this test, we can detect parallelization or symmetry errors using only a single run. These messages are of the form:
```
        Predictor 1 up Layer 1 redundant v-comps  3.6392E-04  3.6623E-04 differ by  -2.3073E-06 at i,j =    5   4 x,y =   2.3862E+02  1.9820E+01 on pe    1
        Predictor 1 up Layer 1 redundant v-comps  3.7382E-04  3.7614E-04 differ by  -2.3201E-06 at i,j =    6   4 x,y =   2.3867E+02  1.9848E+01 on pe    1
        Predictor 1 up Layer 1 redundant v-comps  3.8362E-04  3.8596E-04 differ by  -2.3336E-06 at i,j =    7   4 x,y =   2.3873E+02  1.9876E+01 on pe    1
```
and can really get verbose. Again, you want to look for the very first thing to be off.


### Concerning bitwise reproduction of simulations

Answers will change when changing computer platforms. Answer changes usually start in the least significant bits in MOM6, as the result of careful coding practices. To explain how we have achieved this, and to explain why we think that it is generally impossible to do better, it is worthwhile to discuss three sources of differences across machines and compilers.

First, we have the order of arithmetic differences. We can and do control operation order by use of parentheses (assuming that compilers respect parentheses). Parentheses are important particularly when taking sums of three or more quantities that can be of either sign, because in this case the answers are not guaranteed to be in the least significant bits. For example 10^20 - 10^20 + 1 might return either 0 or 1 with 64 bit floating point arithmetic, depending on the order of the sums. In some cases, like in the denominators of the MOM6 tridiagonal solvers, there is a right order of arithmetic that gives the right answer, and we carefully enforce this order with parentheses and by introducing temporary variables that ensure that only the most devious compiler optimization would get the wrong answer. In other cases, like the spatial averaging of four points, MOM6 uses the sets of parentheses that give an answer that is invariant to the rotation of the problem. In still other cases, like the sum of three or more tendencies in the momentum equations, there is no "right" order, but we still use parentheses so that we get the same order of sums, regardless of compiler settings. When taking products of multiple terms (but not exact powers of two), the answers can differ in the least significant bit; while this can be controlled with parentheses, in MOM6 we have not been systematic about forcing the products to be taken in the same order. We also use a special extended-fixed-point representation to get order-invariant sums across processors for things like global energy metrics and tests of conservation properties (see Hallberg & Adcroft, 2014, Parallel Computing).

Different compilers use different math libraries for transcendental functions, like sin, cos, or tanh, and may choose to use either libraries or hardware-encoded algorithms (on some machines) for common functions sqrt, exp and even division. Although the differences in these functions should only show up in the least significant bits, we do not know of any practical way to control these differences. Hence, different compilers will always give different answers.

Different machines use algorithms for floating point operations. For example, they may use more bits inside of the chip, even if the result that is stored to memory is in a standard 64-bit format. We thus expect that different machines will always give different answers, even when the same compiler and compiler settings are used. However, it is our expectation that these differences will also arise in the least significant bits.

However, in an ocean model, we are dealing with nonlinear (often chaotic) systems of equations with discrete logical branches, and we are often interested in tests that run long enough to ensure that even subtle differences in macroscopic metrics will be detected. We therefore do not expect differences that arise in the last significant bits will stay there, nor that solutions that differ even at leading order after a while are necessarily wrong. This is why our testing has emphasized bitwise identical reproduction of answers on whatever machines and compilers will actually be used.



## Policies

- [[Detailed repository conventions and policies|MOM6-repository-policies]]
- [Coding style guide](https://github.com/NOAA-GFDL/MOM6/wiki/Code-style-guide)


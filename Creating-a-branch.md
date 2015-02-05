# Creating a branch

When you are making a set of related code or configuration changes if is best practice to do so on a specific branch. Our [branch naming policy](https://github.com/CommerceGov/NOAA-GFDL-MOM6-examples/wiki/MOM6-repository-policies#branches-on-mom6-repositories) recommends branch names of the form `user/abc/description` for personal updates or `dev/description' for updates you are working on collectively.

To create your new branch:
```
git checkout dev/master
git branch user/abc/my_little_idea
git checkout user/abc/my_little_idea
```
where `abc` are your user initials (we typically use initials for legacy reason but you could use your GitHub account name if you prefer) and `my_little_idea` is a descriptive branch name. Notice that the first step was to checkout `dev/master`. This ensures the branch originates from `dev/master` which is a generally good idea although there are occasions where you might branch from another branch.

Without the second checkout, the current working directory would still show `dev/master`. The `git branch` creates the branch but does not move you on to it.

At a later stage, if you want to share your branch, you will need to push your branch upstream to GutHub with
```
git push origin user/abc/my_little_idea
```
Thereafter, when you are on your branch, a simple `git push` will push to the correct remote branch.
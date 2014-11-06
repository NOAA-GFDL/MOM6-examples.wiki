# Sub module has modified content

If a `git status` shows that MOM6 (or an other sub-module) has "modified content" or "untracked content" then it means you have local edits in that directory, e.g.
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

In this instance, you should `cd src/MOM6` and follow the [[Commit procedure for MOM6 and MOM6-examples]].

For other workflow procedures see [[Workflow for developers]].
Sections:
- [Initial setups](#initial-setup)
- [Developing source code](#developing-source-code)
- [Submitting a github pull request](#submitting-a-github-pull-request)
- [Evaluating a pull request via the gitlab pipeline](#evaluating-a-pull-request-via-the-gitlab-pipeline)
- [Handling a GitHub pull request manually](#handling-a-github-pull-request-manually)

***

# Initial setup

## Working with two remotes (your fork and NOAA-GFDL/MOM6)

Here, we assume that the remote "origin" points to the NOAA-GFDL/MOM6 repository and that "myfork" is a remote pointing to a user's fork. This might have been set up as follows:

```bash
git clone https://github.com/NOAA-GFDL/MOM6.git MOM6
cd MOM6
git remote add myform git@github.com:<github_account>/MOM6.git
```

You are free to name the remotes whatever you like, or setup "origin" to point to your fork, etc. We recommend reading some documentation on [git remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) and [github forks](https://guides.github.com/activities/forking/).

## Working with only one remote (your own fork)

It is possible to avoid using multiple remotes which might be less confusing for beginners but does require a typing out a long url when updating. Instead of the above, the user forks the repository on the GitHub website and then:

`git clone git@github.com:<github_account>/MOM6.git MOM6`

where <github_account> is their GitHub user id (GitHub will provide the url and clone instruction on the website). The developer can now push and pull at will to their own repository. They should not work on dev/master or dev/gfdl. However, their repository will not be up to date with the parent MOM6 repository. Updating and staying in sync is up to the user. To sync dev/master on the user's fork (not necessary):

1. `git checkout dev/gfdl`
2. `git pull https://github.com/NOAA-GFDL/MOM6.git dev/gfdl`
3. `git push`

To merge the latest dev/master unto a user branch on a user's fork:
1. `git checkout user_branch_name`
2. `git pull https://github.com/NOAA-GFDL/MOM6.git dev/master`

The rest of this page assumes the setup with two remotes.

# Developing source code

The usual workflow for updating code is as follows.

1. Develop code

    1. on dev/gfdl, update to latest code:
      ```bash
      git checkout dev/gfdl
      git pull origin
      ```

    2. create a feature branch
      `git checkout -b new_branch`

    3. edit code

    4. compile

    5. run tests

    6. check model output

    7. debug and iterate through steps iv-vi.

2. Commit updates (to working repository)

    5.  `git add <files>`

    6.  `git commit` (see the [commit log guidelines](#commit-logging-guidelines))

3. Push updates to your fork on GitHub

    9.  `git push myfork new_branch`

4. Submit pull request

    - This requires going to github webpage for you fork, selecting you branch and filling out a form. See "[pull request](#submitting-a-github-pull-request)" for details.

# Submitting a GitHub pull request

When you have code ready to submit to the core developers to merge onto dev/gfdl you should make a "pull request". This is managed via the github website.

1. Navigate to the relevant branch on your fork (either via the branch tab or the pull down menu in the commits tab).

2. Click the green icon, ![image alt text](images/compare_review_create.png), near the top left, with a mouse-over that reads "Compare, review, create pull request".

3. The next page shows you the change relative to where you start your branch on dev/master.

4. Click ![image alt text](images/create_pull_request.png).

5. Fill out a descriptive but succinct title

6. In the comment box, please summarize all the commits involved and explain or justify the code changes.

7. Then click ![image alt text](images/send_pull_request.png) and you are done.


***

(The following sections are meant for core developers)

# Evaluating a pull request via the gitlab pipeline

Pull requests should be handled expediently to avoid stale code developing conflicts. Conflicts mean more work. Pull requests are sent out as notifications (emails and message on the website) but can be found in the right-side column of icons: ![image alt text](images/pull_requests.png).

It is recommended to have a separate working directory for triggering tests on the pipeline. This avoids disrupting your development workflow.

## 1. Setup

You will need two remotes, one for NOAA-GFDL/MOM6 and the other for the gitlab pipeline repository:

```bash
git clone https://github.com/NOAA-GFDL/MOM6.git MOM6
git remote add gitlab git@gitlab.gfdl.noaa.gov:ogrp/MOM6.git
```
you will also need to edit a line in MOM6/.git/config so that the origin section reads:
```
[remote "origin"]
        url = https://github.com/NOAA-GFDL/MOM6.git
        fetch = +refs/heads/*:refs/remotes/origin/*
        fetch = +refs/pull/*/head:refs/remotes/origin/pr/*
```

## 2. Review code

In a browser, go to the individual pull request under https://github.com/NOAA-GFDL/MOM6-examples/pulls .

There are three tabs: "Conversation", "Commits", and "Files changed". Examine all three.

Feedback and reviews are submitted under the "Files changed" tab by clicking "Review changes". 

## 3. Trigger a test

Assign the pull request to your self on GitHub to indicate that the request is being evaluated.

To trigger a test, fetch the pull request from github and then push it as a branch to gitlab. A typical session looks like:

```
.../MOM6> git fetch
remote: Counting objects: 6, done.
remote: Total 6 (delta 5), reused 6 (delta 5), pack-reused 0
Unpacking objects: 100% (6/6), done.
From github.com:NOAA-GFDL/MOM6
 * [new ref]         refs/pull/551/head -> origin/pr/551

.../MOM6> git checkout pr/551
Branch pr/551 set up to track remote branch pr/551 from origin.
Switched to a new branch 'pr/551'

.../MOM6> git push gitlab pr/551
Counting objects: 13, done.
Delta compression using up to 48 threads.
Compressing objects: 100% (13/13), done.
Writing objects: 100% (13/13), 1.62 KiB | 0 bytes/s, done.
Total 13 (delta 10), reused 0 (delta 0)
To gitlab.gfdl.noaa.gov:ogrp/MOM6.git
 * [new branch]      pr/551 -> pr/551
```

You can monitor the test at https://gitlab.gfdl.noaa.gov/ogrp/MOM6/pipelines.

## 3. Report results and merge

In a browser, go to the individual pull request page under https://github.com/NOAA-GFDL/MOM6/pulls .

If the pull request failed tests, report the results in the comment box under the "Conversations" tab.

If the pull request passed tests _AND_ is being accepted, click ![Merge pull request](images/merge_pull_request.png) under the "Conversations" tab" and report the results there.

# Handling a GitHub pull request manually

If there are expected to be changes in model output (documentation or results) then updates to MOM6-examples and the regressions repository should be handled simultaneously which is best managed by hand.

This section assumes you are prepared to meet the dev/master requirements for testing, described in [Policies for dev/gfdl](https://github.com/adcroft/MOM6-examples/wiki/MOM6-repository-policies/_edit#policies-for-devgfdl).

The workflow to handle a pull request is as follows but GitHub provides command-line instructions within the "Conversation view" for each pull request:

1. Assign the request to yourself by clicking "Assignee" and then your <github_account> id.

2. Click the blue words command line which will expand the commands you will use to obtain the code. Something like

```
git fetch origin
git checkout -b user-aja-stuff origin/user-aja-stuff
git merge dev/master
```

What this does is checkout the branch user/aja/stuff and then makes sure it is up to date with dev/master by merging in the latest code.

3. Compile and run the tests as if you were [testing a mod on dev/master](#policies-for-devmaster).

4. If everything passes muster, you should now merge back onto dev/master with:
```
git checkout dev/master
git merge --no-ff user/aja/stuff
```
5. The last step is to push your changes to github. There is a choice here:

    1. You can simply issue `git push origin dev/master`. The pull request should now appear as "closed" on the web-site.
    2. OR, if there were no conflicts and the web-page has the icon ![Merge pull request](images/merge_pull_request.png) you can complete the merge via the web. This latter option has one advantage which is that you can annotate the handling of the request ie. write comments whilst closing the request.

Comment: The testing procedure is time consuming and not easy to replicate without significant computational resources. The whole testing procedure takes approximately 15-30 minutes and involves running over a hundred tests with half a dozen executables. The core developers have each independently developed their own method of running these tests. It is not uncommon for the different methods to disagree, which has inevitably led us to uncovering subtle bugs. The gitlab pipeline is more extensive yet and is a superset of the tests that the core developers run manually.
# Setups for collaborators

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

Next see [[Obtaining make templates from FRE]] or return to [[Installing MOM6 and SIS2]].
# When and where to branch

We use branches for code that either needs to be evaluated via a pull request or should be kept aside. With the three-repository setup there is a question of where a branch (and associated pull request) should be made.
* If your explicit changes are only in `src/MOM6/` then make the branch within `src/MOM6/` and the [pull request for MOM6](https://github.com/CommerceGov/NOAA-GFDL-MOM6/pulls).
  - if the arere implied changes (e.g. changes answers or parameter documentation in MOM6-examples) then a branch in MOM6-examples is also needed unless are not submitted those answer changes - we will see those changes when we evaluate the MOM6 pull request.
* If your explicit changes are only in `src/SIS2/` then make the branch within `src/SIS2/` and the [pull request for SIS2](https://github.com/CommerceGov/NOAA-GFDL-SIS2/pulls).
* If your explicit changes are only in `MOM6-examples/` (e.g. in `tools/` or `ocean_only/`) then make the branch within `MOM6-examples/` and the [pull request for MOM6-examples](https://github.com/CommerceGov/NOAA-GFDL-MOM6/pulls).
* If you have explicit change in both `MOM6-examples/` and `src/MOM6` (or other sub-module) then we need the same branch made in both. Only one [pull request for MOM6](https://github.com/CommerceGov/NOAA-GFDL-MOM6/pulls) is necessary (a corresponding pull request for MOM6-examples would be OK but redundant).

For other workflow procedures see [[Workflow for developers]].
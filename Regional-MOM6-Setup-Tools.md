# Regional MOM6 Setup Tools

Welcome to the Regional MOM6 Setup Tools hub! This page provides a short guide of available tools to set up regional MOM6 runs. The goal of these tools is to help users sidestep some of the tricky parts of getting regional MOM6 to run in the first place. Some things these tools do:

- **Object Oriented Experiment & Segment Classes** - Set up and modify a regional case and run configs through a Python API
- **Regridding from Reanalysis Products** - Pull boundary and initial conditions straight from GLORYS, JRA, and other reanalysis sources onto your regional grid
- **Metadata Encoding** - Write self-describing and reproducible grids, forcings, and run configurations, so a case can be rebuilt or audited later
- **Input file Generation** - Auto-generate `MOM_input`, `MOM_override`, and related config files consistent with your grid and forcing choices
- **Grid Generation** - Build regional grids for any domain

## Available Tools

### CrocoDash

CrocoDash is part of the CROCODILE project, a (US) NSF-funded cyberinfrastructure collaboration between the NSF National Center for Atmospheric Research (NSF NCAR) and the Woods Hole Oceanographic Institution (WHOI).

CROCODILE’s goal is to build a community of practice around regional ocean modeling for studying ocean physics, the carbon cycle, and more, by creating and curating a common set of open-source tools.

CrocoDash is a Python package designed to set up regional Modular Ocean Model 6 (MOM6) cases within the Community Earth System Model (CESM), and integrates with an ecosystem of CROCODILE regional tools (DART, model2obs, AI tools).

| Resource | Link |
|---|---|
| Documentation | [https://crocodile-cesm.github.io/CrocoDash/latest/](https://crocodile-cesm.github.io/CrocoDash/latest/) |
| Code | [https://github.com/CROCODILE-CESM/CrocoDash](https://github.com/CROCODILE-CESM/CrocoDash) |
| Examples / Notebooks | [https://crocodile-cesm.github.io/CrocoGallery/latest/](https://crocodile-cesm.github.io/CrocoGallery/latest/) |
| Contact | [Open an Issue](https://github.com/CROCODILE-CESM/CrocoDash/issues) |

### Regional_mom6 (rmom6)

Regional_MOM6 (rmom6) is developed as part of the COSIMA (Consortium for Ocean-Sea Ice Modelling in Australia) community. rmom6 utilises NCAR’s mom6_forge for grid and topography generation / modification.

rmom6 is a Python package for automatic generation of regional configurations for the Modular Ocean Model version 6 (MOM6). This includes the creation of all input forcing and configuration files, the user only needs to supply an executable. It is machine agnostic, allowing close alignment with the CROCODILE project at NCAR and allowing international users to run on their own computing infrastructure. For users on Australian supercomputers, the regional configuration will work “out of the box”.

Rmom6 can be used standalone to just set up mom6 domains (either for FMS or NUOPC instances of MOM6), or as part of CrocoDash.

| Resource | Link |
|---|---|
| Documentation | [https://regional-mom6.readthedocs.io/en/latest/](https://regional-mom6.readthedocs.io/en/latest/) |
| Code | [https://github.com/COSIMA/regional-mom6](https://github.com/COSIMA/regional-mom6) |
| Examples / Notebooks | [https://regional-mom6.readthedocs.io/en/latest/demos.html](https://regional-mom6.readthedocs.io/en/latest/demos.html) |
| Contact | [Open an Issue](https://github.com/COSIMA/regional-mom6/issues) |

### CEFI-regional-MOM6

CEFI-regional-MOM6 contains essential tools, XML files, and source codes for collaborators of the Climate, Ecosystems, and Fisheries Initiative (CEFI) to conduct ocean physical-biogeochemical simulations for climate-scale applications, including seasonal predictions (12 months), decadal predictions (10 years), and multi-decadal projections (to the end of the 21st century).

The Changing Ecosystems and Fisheries Initiative is a cross-NOAA effort to safeguard America’s marine and Great Lakes resources, coastal communities, and economies in the face of rapidly changing ocean conditions.

| Resource | Link |
|---|---|
| Documentation | [https://cefi-regional-mom6.readthedocs.io/en/latest/index.html](https://cefi-regional-mom6.readthedocs.io/en/latest/index.html) |
| Code | [https://github.com/NOAA-GFDL/CEFI-regional-MOM6](https://github.com/NOAA-GFDL/CEFI-regional-MOM6) |
| Examples / Notebooks | [https://cefi-regional-mom6.readthedocs.io/en/latest/RunNWA12.html](https://cefi-regional-mom6.readthedocs.io/en/latest/RunNWA12.html) |
| Contact | [oar.gfdl.cefi-support@noaa.gov](mailto:oar.gfdl.cefi-support@noaa.gov) |

## Which tool should I use (briefly)?

> **Note:** This following table is meant to give only a few guiding points. We encourage you to use whatever tool you think is best for your needs, and we actively encourage cross-collaboration between projects and tools. If you find a tool useful in an unexpected context, we'd love to hear about it!

| Use Case | Recommended Tool |
|---|---|
| Want to do coupled climate modeling? Have CESM ported onto your system? | **CrocoDash** might be for you! CESM supports easy coupling and powerful infrastructure for climate-timescale runs. CrocoDash plugs easily into CESM infrastructures to setup regional MOM6 runs. |
| Want to use an independent, machine-agnostic regional MOM6 setup tool? Are you using ACCESS-NRI’s MOM6 releases? Or an Australian NCI supercomputer? | **regional_mom6** might be for you! Regional_mom6 has a special emphasis on being independent of supercomputers and runs on several systems including COSIMA & NCAR supercomputers. |
| Are you interested in using one of the NOAA operational regional domains around US Coasts? Do you work for NOAA? | **CEFI** might be for you! There are five supported CEFI regional domains (Northwest Atlantic, Northeast Pacific, Main Hawaiian Islands, Arctic, and Great Lakes) which cover the US coast. These domains are used for hindcasts, forecasts, and projections; some products are still in development. |
| Want to go it alone? | You don’t need to use these tools! Each of these tools abstracts varying amounts of the process away. That’s for all the reasons discussed here, but you’ll never get a better understanding of your forcings and model setup than going it alone. The regional MOM6 community is thriving and willing to help! Check out the regional MOM6 monthly meeting, the forums, or the MOM6 GitHub! |

# Obtaining INPUT data sets

Some experiments have input data sets that are placed in an `INPUT/` sub-directory of the example. For example `tree ocean_only/global` yields:
> ```
> % tree ocean_only/global
> ocean_only/global
> |-- INPUT
> |   |-- 31Layer_zgrid.nc -> .datasets/global/siena_201204/INPUT/31Layer_zgrid.nc
> |   |-- GOLD_IC.2010.11.15.nc -> .datasets/global/siena_201204/INPUT/GOLD_IC.2010.11.15.nc
> |   |-- OM3_zgrid.nc -> .datasets/global/siena_201204/INPUT/OM3_zgrid.nc
> |   |-- README -> .datasets/global/siena_201204/mosaic.unpacked/README
> |   |-- atmos_hgrid.nc -> .datasets/global/siena_201204/mosaic.unpacked/atmos_hgrid.nc
> |   |-- atmos_mosaic.nc -> .datasets/global/siena_201204/mosaic.unpacked/atmos_mosaic.nc
> |   |-- atmos_mosaic_tile1Xland_mosaic_tile1.nc -> .datasets/global/siena_201204/mosaic.unpacked/atmos_mosaic_tile1Xland_mosaic_tile1.nc
> |   |-- atmos_mosaic_tile1Xocean_mosaic_tile1.nc -> .datasets/global/siena_201204/mosaic.unpacked/atmos_mosaic_tile1Xocean_mosaic_tile1.nc
> |   |-- geothermal_heating_cm2g.nc -> .datasets/global/siena_201204/INPUT/geothermal_heating_cm2g.nc
> |   |-- grid_spec.nc -> .datasets/global/siena_201204/mosaic.unpacked/grid_spec.nc
> |   |-- gustiness_qscat.nc -> .datasets/global/siena_201204/INPUT/gustiness_qscat.nc
> |   |-- land_hgrid.nc -> .datasets/global/siena_201204/mosaic.unpacked/land_hgrid.nc
> |   |-- land_mask.nc -> .datasets/global/siena_201204/mosaic.unpacked/land_mask.nc
> |   |-- land_mosaic.nc -> .datasets/global/siena_201204/mosaic.unpacked/land_mosaic.nc
> |   |-- land_mosaic_tile1Xocean_mosaic_tile1.nc -> .datasets/global/siena_201204/mosaic.unpacked/land_mosaic_tile1Xocean_mosaic_tile1.nc
> |   |-- mosaic.nc -> .datasets/global/siena_201204/mosaic.unpacked/mosaic.nc
> |   |-- ocean_forcing_daily.nc -> .datasets/global/siena_201204/INPUT/ocean_forcing_daily.nc
> |   |-- ocean_forcing_monthly.nc -> .datasets/global/siena_201204/INPUT/ocean_forcing_monthly.nc
> |   |-- ocean_hgrid.nc -> .datasets/global/siena_201204/mosaic.unpacked/ocean_hgrid.nc
> |   |-- ocean_mask.nc -> .datasets/global/siena_201204/mosaic.unpacked/ocean_mask.nc
> |   |-- ocean_mosaic.nc -> .datasets/global/siena_201204/mosaic.unpacked/ocean_mosaic.nc
> |   |-- ocean_precip_monthly.nc -> .datasets/global/siena_201204/INPUT/ocean_precip_monthly.nc
> |   |-- ocean_vgrid.nc -> .datasets/global/siena_201204/mosaic.unpacked/ocean_vgrid.nc
> |   |-- seawifs_1998-2006_GOLD_smoothed_2X.nc -> .datasets/global/siena_201204/INPUT/seawifs_1998-2006_GOLD_smoothed_2X.nc
> |   |-- sgs_h2.nc -> .datasets/global/siena_201204/INPUT/sgs_h2.nc
> |   |-- tideamp.nc -> .datasets/global/siena_201204/INPUT/tideamp.nc
> |   `-- topog.nc -> .datasets/global/siena_201204/mosaic.unpacked/topog.nc
> |-- MOM_input
> |-- MOM_memory.h
> |-- MOM_override
> |-- MOM_parameter_doc.all
> |-- MOM_parameter_doc.short
> |-- available_diags.000000
> |-- diag_table
> |-- input.nml
> |-- timestats.gnu
> |-- timestats.intel
> `-- timestats.pgi
> ```

The files are actually links relative to a non-existent link `.datasets`. This link can be pointed to either a local installation of the data sets or a shared installation (.e.g `/archive/gold/datasets` or `/lustre/f1/pdata/gfdl_O/datasets`).

Follow the instructions below to create a `.datasets` link. Then see [[Setup for developers]] or [[Compiling MOM6 in ocean-only mode]].

## On _gaea_

In the `MOM6-examples/` directory, type:
```
ln -sf /lustre/f1/pdata/gfdl_O/datasets .datasets
```
You only have to do this once.

# Download and unpack a tarball

T.B.D.

Next to [[Compiling MOM6 in ocean-only mode]]
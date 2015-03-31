# Compiling MOM6

We build different executables depending on the coupled mode of the model. All modes require MOM6 and FMS source code. When used in ice-ocean mode, whether with SIS or SIS2, we must link in a "null" land- and atmosphere-models. In fully coupled mode you also need the full land and atmosphere source codes. Not all these source codes are available via GitHub at this time.

## Phases of a compilation

1. Create a `path_names` file that contains the relative path to the source files. This uses the `list_paths` tools which ships with FRE.
1. Create a `Makefile` that will compile your library or executable. This uses the `mkmf` tool which ships with FRE.
1. Compile your library or executable.

We typically apply above steps either component-by-component (the usual method within FRE scripts) or, in these pages, applied to FMS and then everything else.

See [[Compiling MOM6 in ocean-only mode]] or [[Compiling MOM6 in MOM6 SIS2 coupled mode]] for explicit examples.



## General comments

Under "Compiling the MOM6 source", the command `-p 'MOM6 -L../../shared/repro -lfms'` bit is a work around: the templates do IGNORE environment variables and mkmf does not provide command line link-path options. We will ask for an enhancement to fix this issue in the future. The work around happens to work but creates an _oddly_ constructed target in the Makefile.

Similarly, passing `-I ../../shared/repro` via the `-o` option to mkmf is making sure that the modules files associated with libfms.a can be found.

Again, to compile in debug mode, change "repro" to "debug" in every place above.



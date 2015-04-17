# FAQ:

## Download

## Compile

### How to set up a build configuration file

...

## Run

### MPP_DO_GLOBAL_FIELD user stack overflow

The mpp I/O software layer needs a big stack. Try increasing the parameter `domains_stack_size` in the `fms_nml` namelist. e.g.
> ```
> &fms_nml
>        domains_stack_size = 9552960
> /
> ```


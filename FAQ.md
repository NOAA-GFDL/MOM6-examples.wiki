# FAQ:

## Download

## Compilation

## Running

### MPP_DO_GLOBAL_FIELD user stack overflow

The mpp I/O software layer needs a big stack. Try increasing the parameter `domains_stack_size` in the `fms_nml` namelist. e.g.
> ```
> &fms_nml
>        domains_stack_size = 9552960
> /
> ```


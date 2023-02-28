# Access
In general, you can stick source code/environments in `/opt/devel/<username>/`. Keep usage in the home directory low if possible.

On each node, there's currently `/data0x` for storing data (it does not have redundancy built in), and `/fast` is a fast scratch disk backed by NVMe. **Please move data off `/fast` when you are not doing active computations on them.**

# Software
Most installed software executables are in `/opt/bin` or somewhere under `/opt`.

The drop-in replacement for `docker` on RHEL is `podman`. Just call `podman` like you would `docker` and it should work.

`conda` is available and you can create your own environment. The `base` environment is very minimal and shared by all users and read only. `mamba` is a faster drop-in replacement for resolving dependencies for `conda`.

# Resources

# Internet interfaces
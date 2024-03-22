# Access
### SSH
All calim nodes are accessible from `lwamaas`. Use the usual tunneling setting. `lwacalimhead` is the head node. Do not run compute heavy work on it. `lwacalim[00-10]` are the compute nodes.

`pdsh` can run parallel commands on different nodes (e.g. `pdsh -w lwacalim[00-10] hostname`) See docs https://linux.die.net/man/1/pdsh

`ssh -Y -C -c aes128-cbc xxx@host` seems to be a good set of options for X forwarding (i.e. using GUI). It enables compression and uses a faster cipher.

See [[ SOCKS5 proxy over SSH ]] for configuring a browser to use proxy for internal domains.

### Spaces
`/home` and `/opt/` are NFS-mounted and shared across calim. In general, you can stick source code/environments in `/opt/devel/<username>/`. Keep usage in the home directory low. **Current quota for each user is 3GB.** See FAQ section for how to lower your home directory usage.

On each node, there's currently `/data0x` for storing data (it does not have redundancy built in), and `/fast` is a fast scratch disk backed by NVMe. **Please move data off `/fast` when you are not doing active computations on them.**

### Lustre
is `/lustre`. Give https://docs.nersc.gov/performance/io/lustre/ a quick read. Important things to keep in mind are:
- lustre does badly with lots of small (<1MB) files. It is also costly to store them. Do not store too many small files (e.g. source code) on lustre. Consider tarring if you must store lots of small files.
- default quota is 18.63TB and 500000 files. `lfs quota -h /lustre` should show usage.

# Software
Most installed software executables are in `/opt/bin` or somewhere under `/opt`.

The drop-in replacement for `docker` on RHEL is `podman`. Just call `podman` like you would `docker` and it should work.

`conda` is available and you can create your own environment. The `base` environment is very minimal and shared by all users and read only. `mamba` is a faster drop-in replacement for resolving dependencies for `conda` ([Docs here](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html)).

# Containers
We are using `podman` for containers. It is a drop-in replacement for `docker`.

Typically root access is needed for running containers. Rootless podman can be enabled on request to an administrator [(Rootless-podman)](https://github.com/ovro-lwa/calim-ops/wiki/Rootless-podman)

# FAQ
### Disk quota exceeded in my home directory???
Quota is 3 GB per user. Run
```
du -sh .
```
from your home directory to see your current usage. To list directory by size, run
```
du -hs -- * .[^.]*
```
Consult your package manager's docs for reconfiguring/moving/cleaning its package cache/environments, etc. Codes and environments should live under `/opt/devel/<your_username>`. Data files should live under `/data0x/`. For a quick fix, first moving a big directory to `/opt/devel/<your-user-name>` and then [symbolic linking](https://www.cyberciti.biz/faq/creating-soft-link-or-symbolic-link/) it to its original location work well enough.
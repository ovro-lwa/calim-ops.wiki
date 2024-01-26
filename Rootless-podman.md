Here are the setups needed for rootless podman. Right now, containers are not shared across nodes (i.e. they are run on a per-node basis).

### for the sudoer
Use the ansible playbook at https://github.com/ovro-lwa/ansible/tree/main/calim-only/apply-subuid-subgid

Do https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md#etcsubuid-and-etcsubgid-configuration

### for the user
The `storage.conf` need to look like the following. Note switching <uid> and nkosogor to whoever is using things. `/data10` to whichever node one is on.
```
(base) [nkosogor@lwacalim10 ~]$ grep -v '#' .config/containers/storage.conf
[storage]
driver = "overlay"
runroot = "/run/user/<uid>"
graphroot = "/data10/nkosogor/containers"
[storage.options]
additionalimagestores = [
]
[storage.options.overlay]
mount_program = "/usr/bin/fuse-overlayfs"
mountopt = "nodev,metacopy=on"
```
Note that `graphroot` should not be NFS-mounted (i.e. not /home or /opt).

Access to mounted volumes and container data paths can be a little wonky. So if there are permission denied issues, consider giving all users read/write/execute access to the mounted volume and `graphroot`.

For more information, see https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md. Also https://github.com/containers/podman/blob/main/troubleshooting.md.
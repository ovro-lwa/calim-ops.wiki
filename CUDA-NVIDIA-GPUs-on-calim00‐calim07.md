Ref https://docs.nvidia.com/cuda/cuda-installation-guide-linux/

This doc has gotten quite good. In particular https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#common-instructions-for-rhel-8-rocky-8.

First I blacklisted the `nouveau` driver following https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#rhel-rocky-and-kylinos.


Then
```
sudo dnf config-manager --add-repo https://developer.download.nvidia.com/compute/cuda/repos/rhel8/x86_64/cuda-rhel8.repo
sudo dnf config-manager --set-enabled cuda-rhel8-x86_64
sudo dnf install cuda-toolkit-12-2 nvidia-driver-cuda kmod-nvidia-latest-dkms nvidia-driver nvidia-driver-NVML
sudo dnf config-manager --set-disabled cuda-rhel8-x86_64
```


I did not want the GUI to use the GPUs so I did the following instead of module install (ref https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#advanced-setup)
```
sudo dnf install cuda-toolkit-12-2 nvidia-driver-cuda kmod-nvidia-latest-dkms nvidia-driver nvidia-driver-NVML
```
then make sure that `/etc/X11/xorg.conf.d/` does not have the nvidia entry in it.

Enable the persistence daemon to reduce latency

```
sudo systemctl enable --now  nvidia-persistenced
```
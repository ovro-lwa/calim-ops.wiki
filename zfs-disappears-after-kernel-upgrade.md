First figure out the kernel version
```
$ uname -r
4.18.0-372.26.1.el8_6.x86_64
```

Then install the headers for this particular kernel version
```
$ sudo dnf install kernel-devel-4.18.0-372.26.1.el8_6.x86_64
```
Make sure that dnf does not try to do wild things before moving on.

The following commands makes zfs (and other dkms modules) for the new kernel [[https://wiki.archlinux.org/title/Dynamic_Kernel_Module_Support#Rebuild_modules]]:

```
sudo dkms autoinstall
```

Then run
```
sudo /sbin/modprobe zfs
```

and then
```
sudo zpool import -a
```

and it should find all the zfs pools.
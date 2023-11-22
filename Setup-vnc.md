23/11/22

Tried this on calim00 following the multiple user setup on
https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/using_the_desktop_environment_in_rhel_8/accessing-the-desktop-remotely_using-the-desktop-environment-in-rhel-8#enabling-multi-user-vnc-access-on-the-server_remotely-accessing-the-desktop-as-multiple-users

First get GUI

```
dnf groupinstall "Server with GUI"
```

disable wayland.

Then set up vnc...
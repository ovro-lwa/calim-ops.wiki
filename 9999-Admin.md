# Ok this is very important
**Do not ever run** `dnf update` or `yum update` without specifying particular packages. **This updates all packages and likely will break things.** Check with another person before installing software.

The package manager for our redhat is dnf, it's a drop-in replacement for yum. If you add a new repo and the instruction tells you to run `dnf update`/`dnf upgrade`/`yum update`/`yum upgrade`, **do not**. Skip that step and go ahead to `dnf install`. It will pull the metadata from the new repo. `dnf makecache` is the command that actually pulls the metadata from all the repos.

# Intro
If you're a sudoer, you should be in the `wheel` group https://en.wikipedia.org/wiki/Wheel_(computing) on every node and should be able to `sudo` from anywhere. To add another user, use something like

```
pdsh -w lwacalim[00-10] 'sudo usermod -a -G wheel <username>'
```
Don't forget lwacalimhead too. To find out who the other sudoers are, `sudo lid -G wheel`

# Make new user
Users are managed with RedHat IdM [https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_identity_management/index](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_identity_management/index). It's basically LDAP + Kerberos + TLS + DNS. The management node is lwacalimhead (which is also the authoritative DNS server for the calim.mcs.pvt domain). User credentials are synchronized across the cluster and used by sssd to authenticate users.

Do not add non-privileged user keys to the `ubuntu` user.

To make new user, first `su ubuntu` to become the ubuntu user.

Under `ubuntu`'s home directory lives `make_user.sh`. Run it with
```
sudo ./make_user.sh
```
It will ask you for info on the user. See comments in the script for what it does and how to use in case of error.

# ansible
Some of the more complicated maintenance tasks are done with ansible runbooks at https://github.com/ovro-lwa/ansible. The yaml files are things that get run by ansible. Typically they contain descriptions of what they do.

# Disk quotas
Home directory: see https://github.com/ovro-lwa/calim-ops/wiki/home-directory-quota-setup

There's no quota on `/opt`.

Lustre: https://docs.aws.amazon.com/fsx/latest/LustreGuide/lustre-quotas.html is pretty good docs. Currently I am only doing per-user quota.

`lfs quota -u <username> /lustre` gives you quota for a certain user.

`sudo lfs setquota -u <users> -b 600000000000 -B 600000000000 /lustre` sets both soft and hard size limit to units of KB.

There's also `-i 500000 -I 500000` that sets number-of-file limits.

# IPMI
Note that one can use `ipmitool` from lwamaas to access the ipmis programmatically. It's nice. For example...
## Power on all nodes
If the script is erased from `lwamaas`, it is the following. Replace $USER with ipmi username and $PASSWORD with password
```bash
#!/bin/bash
# Use ipmi tool to talk to calim IPMI and turn nodes on.

echo 'Turning on the head node..'
ipmitool -I lan -H lwacalimheadipmi -U $USER -P $PASSWORD power on
echo 'Wait 60s...'
sleep 60
echo 'Go on to the rest of the nodes.'
for i in {00..10}; do ipmitool -I lan -H lwacalim${i}ipmi -U $USER -P $PASSWORD power on; done
```

## Access IPMI web interface
Current solution sans vnc on the head node is to tunnel the port 443 on the ipmi hostname to some local port. e.g.
```
ssh -L 29443:<hostname-of-ipmi>:443 <some-user>@<some-gateway-node> -N
```
And then go to web browser and go to `https://localhost:29443`. The https part is important. I don't think this works with the SOL console. [SOCKS5 proxy](https://github.com/ovro-lwa/calim-ops/wiki/3-SOCKS5-proxy-over-SSH) also works well.

# DNS server on lwacalimhead
Redhat IdM uses BIND (named) which serves as a DNS. To add an entry, do, for example
```
$ ipa dnsrecord-add
Record name: rabbitmq
Zone name: calim.mcs.pvt
Please choose a type of DNS resource record to be added
The most common types for this type of zone are: A, AAAA

DNS resource record type: A
A IP Address: 10.41.0.74
  Record name: rabbitmq
  A record: 10.41.0.74
```
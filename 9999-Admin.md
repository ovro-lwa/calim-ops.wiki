## Rule number one
**Do not ever run** `dnf update -y`. **This updates all packages and likely will break things.**

## If you're a sudoer...
You should be in the `wheel` group on every node and should be able to `sudo` from anywhere.

Note that the `wheel` group isn't shared on NIS (any group with GID < 1000 i.e. "system" groups isn't). So to add a user to sudoer, one needs to run the command to add them to the `wheel` group on every node.

## Make new user
Users are managed with RedHat IdM [https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_identity_management/index](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_identity_management/index) these days. It's basically LDAP + Keberos + CA cert. The management node is lwacalimhead.

To make new user, first run `kinit admin` on lwacalimhead and authenticate with the usual password. Then run something like

```
ipa user-add mrlalond --first='Marc-Olivier' --last=Lalonde --shell=/bin/bash --sshpubkey='ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCuBi7gN+tGLXyFPKwlpf4ipW5/8QWUt/dcL+u2zKInUp5M4XdZRC2n/I2kOQD9r99zXWwZHLddedQjKglW/+yvVH+AMWtSsieyd8QZ1jgPqU/Ab1eTERtPSMS//0E4PKAWwchh9tGouJnpzXiRANgBwsXG7has8HwGSOSt54veMJHh3BMzUcYXcOzzDAqPnqvtGLTxEK5bA2+8oF/LOcyTNv2Lydj4LZhE1Ifc8mjo4fXEt2SDVFR8ZMyATeLKtoAKuUJS70SmPVIBDhbYtGwvqD9190tn45a22B4VJXM3HQKeGQt2VwPqWYaTCV3Kpj4XkVwzcyojXIyh9UAPByDieyGk7C6dx1Kt9HoCbql7dw5iKCE7VRUjwnjR53oNsgpapBUOX140T0rDkCisj+xe6xH3ImsLbtDfigmIgaKnz8ZoVPyWFyqF1ZcXBimhQEl75JSYWfyaJV6H8iUtE2DWaCMrjd9ri4F5xpZo7RY2VWz+zbMbokH+isJ4lizpoLs= mrlalond@asu.edu'
```
with the keys and names replaced with the user's.

Under `ubuntu`'s home directory lives `make_user.sh`. Run it with
```
sudo ./make_user.sh <username>
```
See comments in the script for what it does and how to use in case of error.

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
And then go to web browser and go to `https://localhost:29443`. The https part is important. I don't think this works with the SOL console. Might need SOCKS proxy (or just get vnc on head node) for that....
## Rule number one
**Do not ever run** `dnf update -y`. **This updates all packages and likely will break things.**

## If you're a sudoer...
You should be in the `wheel` group on every node and should be able to `sudo` from anywhere.

Note that the `wheel` group isn't shared on NIS (any group with GID < 1000 i.e. "system" groups isn't). So to add a user to sudoer, one needs to run the command to add them to the `wheel` group on every node.

## Make new user
IMPORTANT: The head node hosts the NIS server, so all user/group related changes (for non-OS-defined users and groups) should be made from here.

Under `ubuntu`'s home directory lives `make_user.sh`. Run it with
```
sudo ./make_user.sh <username>
```
See comments in the script for what it does and how to use in case of error.

Then **append** the user's public key to `authorized_keys`. There's an existing key in there meant for ssh'ing among the calim nodes.

If the user requires access to the `pipeline` user, add their public key.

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
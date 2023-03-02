## If you're a sudoer...
`sudo su ubuntu` on lwcalimhead. Then ssh over to other nodes and sudo on them. Only ubuntu is a sudoer on all nodes.

## Make new user
Under `ubuntu`'s home directory lives `make_user.sh`. Run it with
```
sudo ./make_user.sh <username>
```
See comments in the script for what it does and how to use in case of error.

Then install the user's public key.

If the user requires access to the `pipeline` user, add their public key.

Then go to `/var/yp` and run
`sudo make` so that new user info gets propagated.

## Access IPMI
Current solution sans vnc on the head node is to tunnel the port 443 on the ipmi hostname to some local port. e.g.
```
ssh -L 29443:<hostname-of-ipmi>:443 <some-user>@<some-gateway-node> -N
```
And then go to web browser and go to `https://localhost:29443`. The https part is important. I don't think this works with the SOL console. Might need SOCKS proxy (or just get vnc on head node) for that....

There's also `ipmitool` that one can use to talk to ipmi.

## Power on all nodes
If the script does not live on `lwamaas`, it is the following. Replace $USER with ipmi username and $PASSWORD with password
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
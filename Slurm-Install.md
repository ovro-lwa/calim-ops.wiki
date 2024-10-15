## Setup

Using lwacalimhead as the Slurm headnode.

### Install Munge

On the headnode:

Create a munge user: `sudo useradd -r -s /usr/sbin/nologin munge`<br>

`sudo dnf install munge`<br>

`sudo dnf install munge-devel`<br>

`sudo dnf install munge-libs`<br>

Create munge key from random numbers: `sudo sh -c "dd if=/dev/random bs=1 count=1024 >/etc/munge/munge.key"`<br>

`sudo chown -R munge:munge /etc/munge`<br>

`sudo chmod 400 /etc/munge/munge.key`<br>

`sudo systemctl enable munge.service`<br>

`sudo chmod 700 /var/log/munge`<br>

`sudo vi /usr/lib/systemd/system/munge.service`<br>
   - Replace `/usr/sbin/munged` with `/usr/sbin/munged --key-file /etc/munge/munge.key`<br>

Confirmed that this line worked by running `sudo -u munge /usr/sbin/munged --key-file /etc/munge/munge.key`<br>

`sudo systemctl enable munge.service`<br>

`systemctl daemon-reload`<br>

`sudo systemctl start munge.service`<br>

Installation repeated on all compute nodes lwacalim[00-10] (commands run with `pdsh -w lwacalim[00-10]`). The munge key was copied to all nodes.

### Install Slurm

In directory `/opt/devel/slurm` `wget https://download.schedmd.com/slurm/slurm-24.05.2.tar.bz2`

Create slurm user: <br>
   - `sudo useradd -r -s /usr/sbin/nologin slurm`<br>
   - `pdsh -w lwacalim[00-10] 'sudo useradd -r -s /usr/sbin/nologin slurm'`<br>

`sudo dnf install rpm-build`

`sudo dnf install pam-devel`

`sudo -u slurm rpmbuild -ta slurm-24.05.2.tar.bz2 -D "_rpmdir /opt/devel/slurm" -D "_topdir /opt/devel/slurm"`

In `/opt/devel/slurm/x86_64`:<br>
   - `sudo dnf localinstall slurm-24.05.2-1.el8.x86_64.rpm slurm-perlapi-24.05.2-1.el8.x86_64.rpm slurm-slurmctld-24.05.2-1.el8.x86_64.rpm slurm-slurmdbd-24.05.2-1.el8.x86_64.rpm`
   - `pdsh -w lwacalim[00-10] 'cd /opt/devel/slurm/x86_64; sudo dnf localinstall slurm-24.05.2-1.el8.x86_64.rpm slurm-perlapi-24.05.2-1.el8.x86_64.rpm slurm-slurmd-24.05.2-1.el8.x86_64.rpm -y'`

### Set Up Directories

`sudo mkdir /var/spool/slurmctld`

`sudo mkdir /var/spool/slurmd`

`sudo chown -R slurm:slurm /var/spool/slurmctld`

`sudo chown -R slurm:slurm /var/spool/slurmd`

`pdsh -w lwacalim[00-10] 'sudo mkdir /var/spool/slurmctld'`

`pdsh -w lwacalim[00-10] 'sudo mkdir /var/spool/slurmd'`

`pdsh -w lwacalim[00-10] 'sudo chown -R slurm:slurm /var/spool/slurmctld'`

`pdsh -w lwacalim[00-10] 'sudo chown -R slurm:slurm /var/spool/slurmd'`

`sudo mkdir /var/log/slurm`

`sudo chown -R slurm:slurm /var/log/slurm`

`pdsh -w lwacalim[00-10] 'sudo mkdir /var/log/slurm'`

`pdsh -w lwacalim[00-10] 'sudo chown -R slurm:slurm /var/log/slurm'`

`sudo mkdir /var/run/slurm`

`sudo chown -R slurm:slurm /var/run/slurm`

`pdsh -w lwacalim[00-10] 'sudo mkdir /var/run/slurm'`

`pdsh -w lwacalim[00-10] 'sudo chown -R slurm:slurm /var/run/slurm'`


### Create Slurm Config File

Create config file using the web interface in slurm.schedmd.com/configurator.html

Add `slurm.conf` file to `/etc/slurm`

`sudo chmod -R 600 /etc/slurm`

`sudo chown -R slurm:slurm /etc/slurm`

Now create a `/etc/slurm` directory on each node and copy the config file into each.

### Set Up Logging Database

Add a `slurmdbd.config` file to `/etc/slurm`

Installing mysql failed because of a clash with mariadb; need to use mariadb instead.

`sudo dnf install mariadb-server`

Start database:<br>
   - `sudo mariadb`
   - `create database slurm_acct_db;`
   - `create user slurm;`
   - `grant all privileges on slurm_acct_db.* to 'slurm'@'%' identified by 'password';`
   - `flush privileges;`
   - `exit`

`sudo systemctl enable slurmdbd`

`sudo systemctl start slurmdbd`

`sudo systemctl status slurmdbd`

`sudo systemctl enable slurmctld`

`sudo systemctl start slurmctld`

`sudo systemctl status slurmctld`

`pdsh -w lwacalim09 'sudo systemctl enable slurmd'`

`pdsh -w lwacalim09 'sudo systemctl start slurmd'`

Check status with: `pdsh -w lwacalim09 'sudo systemctl status slurmd'`


### Get UIDs to Align Across Nodes

We are using UID 387

`pdsh -w lwacalim[00-10] 'sudo groupmod -g 387 slurm'`

`pdsh -w lwacalim[00-10] 'sudo usermod -u 387 -g 387 slurm; sudo chown -R slurm:slurm /var/log/slurm /var/run/slurm'`

`pdsh -w lwacalim[00-10] "sudo chown -R slurm:slurm /etc/slurm"`

`pdsh -w lwacalim[00-10] 'sudo systemctl restart slurmd'`

`sudo systemctl restart slurmctld`

`sudo systemctl restart slurmdbd`

See logs: `sudo tail -f /var/log/slurm/slurmd.log`


### Configure Firewall

Check the status of the firewall with `sudo systemctl status firewalld`

Add ports to the firewall:
   - `sudo firewall-cmd --permanent --zone=public --add-port=6817/tcp`
   - `sudo firewall-cmd --reload`
   - `sudo firewall-cmd --permanent --zone=public --add-port=6819/tcp`
   - `sudo firewall-cmd --reload`


### Configure CGroup

Create file `/etc/slurm/cgroup.conf` with contents [https://github.com/SchedMD/slurm/blob/master/etc/cgroup.conf.example](https://github.com/SchedMD/slurm/blob/master/etc/cgroup.conf.example)


### Set Up Partitions

Edited the COMPUTE NODES section in `/etc/slurm/slurm.conf` to read:

```
PreemptMode=requeue
PreemptType=preempt/partition_prio
NodeName=lwacalim[00-10] CPUs=40 RealMemory=400000 State=UNKNOWN
PartitionName=general Nodes=ALL Default=YES MaxTime=INFINITE State=UP PriorityTier=1 PreemptMode=requeue Shared=NO
PartitionName=solar Nodes=lwacalim[06-10] MaxTime=INFINITE State=UP PriorityTier=2 PreemptMode=off Shared=NO
PartitionName=nointerrupt Nodes=lwacalim[00-05] MaxTime=INFINITE State=UP PriorityTier=1 PreemptMode=off Shared=NO
```

Copied the modified `slurm.conf` file to each node.


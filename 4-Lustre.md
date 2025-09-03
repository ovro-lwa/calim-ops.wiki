# General

The definitive guide for lustre is at https://doc.lustre.org/lustre_manual.xhtml.

# Striping
### pools
There are a bunch of pools, oss1 - oss8, corresponding to each OST server. We try to put different subbands on different nodes.

### Data on MDT (DoM) for small files
The following puts the first 0.5MB of each file (and files smaller than that) on the MDT. The rest lives with stripe count 1.
```
lfs setstripe -E 0.5M -L mdt -E -1 -c 1 .
```
(Ref https://jira.whamcloud.com/secure/attachment/28729/DOM_user_guide.pdf&ved=2ahUKEwifxJiphr6FAxWnHkQIHTjwBW0QFnoECCEQAQ&usg=AOvVaw1bdWkJq9kZo4O58xHA-J5L)

# Checking quotas

See how much people are using:

`for u in *; do sudo lfs quota -h -u $u /lustre; done`

Within a single sub-directory, just do:

`du -sh *` (and wait).

# Setting quotas

Set the quota like so:

`sudo lfs setquota -u <username> -b 25T -B 50T /lustre/`

The hard limit in bytes (-B) must be higher than the soft limit (-b). Setting any limit to 0 means "no limit".

# Troubleshooting
### OSS/OST offline
need to mark the OSTs as inactive on both the MGS and all the clients so that I/O don't hang.

For each OST (do it for the right OST), on the MGS, do
```
[ubuntu@lwastormds ~]$ sudo lctl set_param osp.lstore-OST0004-osc-MDT0000.active=0
```

For clients, do (also change the OST number)
```
pdsh -w lwacalim[00-10] 'sudo lctl set_param osc.lstore-OST0004-*.active=0'
```

### the lustre systemctl service on OSSs
It manages the mounting of OSTs. So if you don't see an OST mounted (say, in `df`), try `systemctl status lustre` to see what happened. And `systemctl restart lustre` if needed to mount the necessary OSTs.

### Migrate data between OSTs

The file system is distributed across OSTs (Object Storage Targets). The stripe count is set to 1, which means that each file is written to a single OST (with redundancy somehow?). Details on usage and striping in https://wiki.lustre.org/Configuring_Lustre_File_Striping.

To see where a given directory is laid out on the file system, use `getstripe`:
```
> lfs getstripe -d /lustre/pipeline/slow/55MHz
stripe_count:  1 stripe_size:   1048576 pattern:       raid0 stripe_offset: -1 pool:          oss05
```

It is possible that the distribution of data across OSTs can become imbalanced. This is especially true if the strip count is 1 (if larger than 1, then individual large files can be split up). If the imbalance between OSTs is larger than a threshold value (default 17%), then lustre will write *new* files to OSTs with low utilization. Details at https://safe.nrao.edu/wiki/bin/view/HPC/LustreRoundRobin.

On lwastor00, we can set a param to define the imbalance threshold (in this case to 10%). If imbalance between OSTs is larger, then it will automatically redistribute:
```
sudo lctl set_param *.*.qos_threshold_rr=10
```
Moving written data between OSTs is called `migration` and usage is described at https://wiki.lustre.org/Handling_Full_OSTs.

### OST failure

Yuping documented steps to manage a failure of an OST in https://github.com/ovro-lwa/lwa-issues/issues/543.

In short, you need to go to `lwastormds` and `sudo lctl set_param osp.lstore-<OSTname>*.active=0`. Then on cal-im, mark OST in the clients with `pdsh -w lwacalim[00-10] 'sudo lctl set_param osc.lstore-<OSTname>*.active=0'`

If you want the data recorders assigned to that OST to continue recording, you need to map it to another OST. On cal-im, go to `/lustre/pipeline/slow`, then figure out which subbands were affected. Then `sudo lfs setstripe --pool <newoss> <subband name>`. Keep track of this, so you can put it back when the OST is brought back up.

### Setting Up Server 

If we replace the chassis (e.g., as for lwastor05) and the OS and data drives are transferred in, then the set up should mostly be related to networking and lustre config. This issue describes some steps: https://github.com/ovro-lwa/lwa-issues/issues/638.
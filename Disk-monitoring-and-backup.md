All of the following are run through systemd timers. Make sure they stay alive.

# scrubbing
scrubbing goes through each disk and make sure that data are not corrupt.
### OST zfs monthly scrubbing
Set up at https://github.com/ovro-lwa/ansible/tree/main/stor-only/zfs-scrub. Each OSS runs its scrub across all three of its OSTs sequentially. OSSs are spaced out by 2 days.

### MDT mdadm scrubbing
`mdcheck_start` is triggered once per month. It logs to `dmesg`.

`mdmonitor` sends email if there's a degraded array.

### Others
`fstrim` runs on all nodes weekly. It's TLC for SSDs.

`zfs-scrub` runs on all calim nodes monthly. 

# backups
`data00` on `lwacalim00` is configured with raidz1. zfs datasets `/data00/home-bak`, `/data00/opt-bak`, `/data00/mdt-bak` have aggressive compression settings.

Backups run and live there. See `backup-home` and `backup-opt` and `backup-mdt` services and timers.

home directory backup is daily to `/data00/home-bak`, with 2 zfs snapshots (`/data00/home-bak@last`, `data00/home-bak@lastlast`).

`/opt` backup is weekly to `/data00/opt-bak` with one snapshot.

Lustre MDT backup at `data00/mdt-bak/mdt.img` is a device-level backup (https://doc.lustre.org/lustre_manual.xhtml#backup_device). It's for disaster recovery. Might want to run it every time lustre is unmounted (so that it is consistent) and make a snapshot. Otherwise it is run once per month.

# rescue backups
`rear` https://github.com/rear/rear for calim nodes lives under `/data00/os-backup` (over NFS). We should be able to use IPMI to mount the rescue image and recover a node from there.
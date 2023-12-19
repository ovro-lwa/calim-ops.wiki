All of the following are run through systemd timers. Make sure they stay alive.

# scrubbing
### OST zfs scrubbing
TODO: come up with a schedule

### MDT mdadm scrubbing
`mdcheck_start` and `mdcheck_continue` are mdadm's (software RAID) scrub operations. mdadm crub run on `lwastormds` first Sunday of the month.

`mdmonitor` sends email if there's degraded array.

### Others
`fstrim` runs on all nodes. It's TLC for SSDs.

`zfs-scrub` on all calim nodes. 

# backups
TODO: MDT block-level backup. home directory and opt backup + snapshots.
All of the following are run through systemd timers. Make sure they stay alive.

# scrubbing
### OST zfs monthly scrubbing
OSS1 to OSS 8 have respectively

`OnCalendar=*-*-07 01:31:00`

`OnCalendar=*-*-09 01:47:00`

`OnCalendar=*-*-11 01:21:00`

`OnCalendar=*-*-13 00:11:00`

`OnCalendar=*-*-15 00:39:00`

`OnCalendar=*-*-17 00:37:00`

`OnCalendar=*-*-19 01:00:00`

`OnCalendar=*-*-21 01:00:00`

### MDT mdadm scrubbing
`mdcheck_start` and `mdcheck_continue` are mdadm's (software RAID) scrub operations. mdadm crub run on `lwastormds` first Sunday of the month.

`mdmonitor` sends email if there's degraded array.

### Others
`fstrim` runs on all nodes. It's TLC for SSDs.

`zfs-scrub` on all calim nodes. 

# backups
TODO: MDT block-level backup. home directory and opt backup + snapshots.
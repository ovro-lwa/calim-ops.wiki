## lwastor03
### Fri Jan 26 18:37:03 2024
```
	    wwn-0x5000cca2b4c90404  FAULTED     10     0     0  too many errors
```

## lwastor03a
### 2024-01-20T21:29:56
```
	    wwn-0x5000cca2b661d5e8  FAULTED     12    15     0  too many errors
```

## lwastor02a
### 2024-01-04T08:38:49
no error count in `zpool status` but dmesg does show the same `hostbyte=DID_TIME_OUT driverbyte=DRIVER_OK` read errors.
```
	    wwn-0x5000cca2b662a208  FAULTED      0     0     0  too many errors
```

## lwastor06a
### 2024-01-01T09:06:33
```
wwn-0x5000cca2b67d5014  FAULTED     12     0     0  too many errors
```

### 2024-01-09T22:55:00
```
	    wwn-0x5000cca2b67d5014  FAULTED     12    25     0  too many errors
```
### Tue Jan 16 19:46:16
```
	    wwn-0x5000cca2b67d5014  FAULTED     16     0     0  too many errors
```

## lwastor01
### 2024-02-08T00:45:35
read errors from `wwn-0x5000cca2b4c98f00`

## lwastor01a
### 2023-12-22T19:25:16
read errors from `wwn-0x5000cca2b6641874`.
### 2023-12-25T03:12:40
same drive


## lwastor01b
### 2024-01-02T01:39:31
```
	    wwn-0x5000cca2b66344c8  FAULTED     11     0     0  too many errors
```

### 2024-01-07T13:17:48

```
	    wwn-0x5000cca2b66344c8  FAULTED    753     0     0  too many errors
```

## lwastor04
### 2023-12-17T10:10:57
```
  pool: lwastor04
	    wwn-0x5000cca2ab4c24ec  FAULTED     15     0     0  too many errors
```
See also https://github.com/ovro-lwa/lwa-issues/issues/503.

### 2024-01-02T02:51:10
oh crap it's a different disk
```
  pool: lwastor04

	    wwn-0x5000cca2ab47c278  FAULTED     13     0     0  too many errors
```

## lwastor04a
### 2023-12-26T19:23:19
This went on for a few hours.
[dmesg-lwastor04a.txt](https://gist.github.com/yupinghuang/6c53536c30a8c1372c2a6a5de6fb67c8)
```
  pool: lwastor04a
 state: DEGRADED
status: One or more devices are faulted in response to persistent errors.
	Sufficient replicas exist for the pool to continue functioning in a
	degraded state.
action: Replace the faulted device, or use 'zpool clear' to mark the device
	repaired.
config:

	NAME                        STATE     READ WRITE CKSUM
	lwastor04a                  DEGRADED     0     0     0
	  raidz2-0                  DEGRADED    53     0     0
	    wwn-0x5000cca2b4cc0ee4  ONLINE       0     0     0
	    wwn-0x5000cca2b66c3790  DEGRADED    31     0     0  too many errors
	    wwn-0x5000cca2b4cbe800  FAULTED     16     0     0  too many errors
	    wwn-0x5000cca2b65a2040  ONLINE       0     0     0
	    wwn-0x5000cca2b65925e8  ONLINE       0     0     0
	    wwn-0x5000cca2b4cedcb4  DEGRADED   292     0     0  too many errors
	    wwn-0x5000cca2b663f03c  DEGRADED   576     0     1  too many errors
	    wwn-0x5000cca2b4ce3e34  FAULTED     25     0     0  too many errors
	    wwn-0x5000cca2b65d03fc  DEGRADED   664     0     0  too many errors
	    wwn-0x5000cca2b66599c0  ONLINE       0     0     0
	    wwn-0x5000cca2b6669950  DEGRADED   889     0     0  too many errors
	    wwn-0x5000cca2b4cbe9bc  DEGRADED    32     0     0  too many errors
```
```
Dec 26 19:23:38 lwastor04 zed[659514]: eid=61 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b4ce3e34-part1 vdev_state=FAULTED
Dec 26 19:37:17 lwastor04 zed[1260053]: eid=95 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b4cbe800-part1 vdev_state=FAULTED
Dec 26 20:13:23 lwastor04 zed[2476258]: eid=129 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b4cbe9bc-part1 vdev_state=FAULTED
Dec 26 20:13:23 lwastor04 zed[2476265]: eid=131 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b4cbe9bc-part1 vdev_state=DEGRADED
Dec 26 20:27:34 lwastor04 zed[3483348]: eid=204 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b4cedcb4-part1 vdev_state=FAULTED
Dec 26 20:27:34 lwastor04 zed[3483355]: eid=205 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b4cedcb4-part1 vdev_state=DEGRADED
Dec 26 20:43:24 lwastor04 zed[1056182]: eid=260 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b65d03fc-part1 vdev_state=FAULTED
Dec 26 20:43:24 lwastor04 zed[1056207]: eid=261 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b65d03fc-part1 vdev_state=DEGRADED
Dec 26 21:01:31 lwastor04 zed[3672859]: eid=327 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b66c3790-part1 vdev_state=FAULTED
Dec 26 21:01:31 lwastor04 zed[3672864]: eid=328 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b66c3790-part1 vdev_state=DEGRADED
Dec 26 22:00:43 lwastor04 zed[919908]: eid=1210 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b663f03c-part1 vdev_state=DEGRADED
Dec 26 22:00:43 lwastor04 zed[919906]: eid=1209 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b663f03c-part1 vdev_state=FAULTED
Dec 26 23:34:42 lwastor04 zed[2580409]: eid=2822 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b6669950-part1 vdev_state=FAULTED
Dec 26 23:34:42 lwastor04 zed[2580433]: eid=2823 class=statechange pool='lwastor04a' vdev=wwn-0x5000cca2b6669950-part1 vdev_state=DEGRADED
```

`zfs scrub` revealed 4 checksum errors. But `smartctl` turned out alright.
```
Dec 27 09:38:44 lwastor04 zed[1562258]: eid=2917 class=checksum pool='lwastor04a' vdev=wwn-0x5000cca2b4cedcb4-part1 size=4096 offset=5169188585472 priority=4 err=0 flags=0x1008b0 bookmark=530:11777928:0:10
Dec 27 15:06:11 lwastor04 zed[1413579]: eid=2918 class=checksum pool='lwastor04a' vdev=wwn-0x5000cca2b663f03c-part1 size=4096 offset=15181647106048 priority=4 err=0 flags=0x1000b0 bookmark=530:6202372:0:1844674>
Dec 27 18:31:50 lwastor04 zed[1642450]: eid=2919 class=checksum pool='lwastor04a' vdev=wwn-0x5000cca2b4cedcb4-part1 size=4096 offset=17203725524992 priority=4 err=0 flags=0x1008b0 bookmark=530:12618157:0:9
Dec 27 18:31:50 lwastor04 zed[1642451]: eid=2920 class=checksum pool='lwastor04a' vdev=wwn-0x5000cca2b4cedcb4-part1 size=4096 offset=17203725492224 priority=4 err=0 flags=0x1008b0 bookmark=530:12618157:0:11

```
### 2024-01-04T08:27:28
```
	    wwn-0x5000cca2b6669950  FAULTED     11     0     0  too many errors
```

## lwastor07a
### 2023-12-28T22:27:18
[lwastor07-2023-12-28-dmesg.txt](https://gist.github.com/yupinghuang/34d0b465b10e68aa4cac80f79bfc42f1)
```
  pool: lwastor07a
 state: DEGRADED
status: One or more devices are faulted in response to persistent errors.
	Sufficient replicas exist for the pool to continue functioning in a
	degraded state.
action: Replace the faulted device, or use 'zpool clear' to mark the device
	repaired.
  scan: scrub repaired 0B in 19:30:01 with 0 errors on Thu Dec 21 11:34:05 2023
config:

	NAME                        STATE     READ WRITE CKSUM
	lwastor07a                  DEGRADED     0     0     0
	  raidz2-0                  DEGRADED     0     0     0
	    wwn-0x5000cca2b4ca4728  ONLINE       0     0     0
	    wwn-0x5000cca2b65bb738  ONLINE       0     0     0
	    wwn-0x5000cca2ab4c2c40  ONLINE       0     0     0
	    wwn-0x5000cca2b6643fc0  ONLINE       0     0     0
	    wwn-0x5000cca2b6621064  FAULTED     10     0     0  too many errors
	    wwn-0x5000cca2b6604f58  ONLINE       0     0     0
	    wwn-0x5000cca2b66184ec  ONLINE       0     0     0
	    wwn-0x5000cca2b4cd3ab0  ONLINE       0     0     0
	    wwn-0x5000cca2b65bb568  ONLINE       0     0     0
	    wwn-0x5000cca2b6618378  ONLINE       0     0     0
	    wwn-0x5000cca2b656479c  ONLINE       0     0     0
	    wwn-0x5000cca2b65d2f54  ONLINE       0     0     0
```

### 2024-01-04T09:31:06

```
	    wwn-0x5000cca2b6618378  FAULTED     16     0     0  too many errors
```

## lwastor08
### 2023-12-24T10:07:53
[lwastor08-2023-12-24-dmesg.txt ](https://gist.github.com/yupinghuang/e015845ead9e636fe7926c9fc1d3e352)
```
  pool: lwastor08
 state: DEGRADED
status: One or more devices are faulted in response to persistent errors.
	Sufficient replicas exist for the pool to continue functioning in a
	degraded state.
action: Replace the faulted device, or use 'zpool clear' to mark the device
	repaired.
  scan: scrub repaired 0B in 1 days 03:30:26 with 0 errors on Sat Dec 23 21:00:50 2023
config:

	NAME                        STATE     READ WRITE CKSUM
	lwastor08                   DEGRADED     0     0     0
	  raidz2-0                  DEGRADED     0     0     0
	    wwn-0x5000cca2b6669b64  FAULTED     12     0     0  too many errors
	    wwn-0x5000cca2ab4d6368  ONLINE       0     0     0
	    wwn-0x5000cca2b6564838  ONLINE       0     0     0
	    wwn-0x5000cca2b665def4  ONLINE       0     0     0
	    wwn-0x5000cca2ab4e32f0  ONLINE       0     0     0
	    wwn-0x5000cca2b4d4ce40  ONLINE       0     0     0
	    wwn-0x5000cca2b4ccc05c  ONLINE       0     0     0
	    wwn-0x5000cca2b4c9c9bc  ONLINE       0     0     0
	    wwn-0x5000cca2b65b1100  ONLINE       0     0     0
	    wwn-0x5000cca2b4cc0abc  ONLINE       0     0     0
	    wwn-0x5000cca2b6509620  ONLINE       0     0     0
	    wwn-0x5000cca2b65e247c  ONLINE       0     0     0
```

## Bonus: disappearance of a lwastor05 disk 2023-10-19
```
Oct 19 08:30:17 lwastor05 smartd[5314]: Device: /dev/sdl, open() of SCSI device failed: No such device
```
```
[ubuntu@lwastor05 ~]$ zpool status
  pool: lwastor05
 state: DEGRADED
status: One or more devices has been removed by the administrator.
      Sufficient replicas exist for the pool to continue functioning in a
      degraded state.
action: Online the device using zpool online' or replace the device with
      'zpool replace'.
  scan: resilvered 127M in 00:00:02 with 0 errors on Wed Oct 18 19:50:17 2023
config:

      NAME                        STATE     READ WRITE CKSUM
      lwastor05                   DEGRADED     0     0     0
        raidz2-0                  DEGRADED     0     0     0
          wwn-0x5000cca2b664eaa8  ONLINE       0     0     0
          wwn-0x5000cca2b662aff8  ONLINE       0     0     0
          wwn-0x5000cca2b66604dc  ONLINE       0     0     0
          wwn-0x5000cca2b6641af8  ONLINE       0     0     0
          wwn-0x5000cca2b660ee44  ONLINE       0     0     0
          wwn-0x5000cca2b65cf494  ONLINE       0     0     0
          wwn-0x5000cca2b4cd3408  ONLINE       0     0     0
          wwn-0x5000cca2b6611664  ONLINE       0     0     0
          wwn-0x5000cca2b661afe8  ONLINE       0     0     0
          wwn-0x5000cca2b65fea4c  REMOVED      0     0     0
          wwn-0x5000cca2b659425c  ONLINE       0     0     0
          wwn-0x5000cca2b66651f4  ONLINE       0     0     0
```
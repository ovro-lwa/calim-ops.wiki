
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
## lwastor08
### Dec 24 10:07:53 2023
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

## Bonus: disappearance of a lwastor05 disk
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
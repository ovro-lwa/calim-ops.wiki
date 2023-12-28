
### lwastor07a 2023-12-28T22:27:18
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
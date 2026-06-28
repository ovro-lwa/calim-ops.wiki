- Go to lwacalimhead
- Remount `/home` with `uquota` in fstab
- Set up from `sudo xfs-quota -X` -- where there's not soft limit and only hard limit. https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/storage_administration_guide/xfsquota
- Source the following from everyone's `.bash_profile`
```
(base) [yuping@lwacalim01 misc]$ cat bash_profile 
# check if a TTY is connected. Probalby doesn't work always.
if [[ -t 1 ]]; then
	/usr/bin/python3 /opt/bin/check_quota.py
fi
```

- XFS (not lustre) quota can be modified with
```
sudo xfs_quota -x -c "limit -u bsoft=2500g bhard=3000g isoft=0 ihard=0 [user]" /home
```
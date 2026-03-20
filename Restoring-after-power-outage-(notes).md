
# Outage on 24 Feb 2026

- [Slide deck](https://docs.google.com/presentation/d/1WdadW78UMfFo4f8ShHwZg-89DDbeq9IbTObGYtC3zWU/edit?usp=sharing)
- A/C shutdown due to blown fuse at 5am.
- A/C back by 2pm, but observing was down for a few days due to a variety of reasons.
- Documenting issues here to aid in future recovery work.
- Standard operations procedure documented at https://caltech.sharepoint.com/sites/ovro/projects/SitePages/Observing-Set-Up.aspx.

# Recovery steps
- From ubuntu@lwamaas, `ssh pi@lwapowersnap.sas.pvt` to power up SNAPs, as in standard procedure.
- From MAAS start GPU servers
  - tunnel to lxdlwamaas:5240
  - Log in to maas web app with user name "maasadmin" and password.
  - Power up ldlwagpu[xx] servers.
  - Be sure to verify that ssh access and all drives are available.
  - interface service may need a restart `pdsh -w ubuntu@lxdlwagpu[01-08] 'sudo systemctl restart openibd`
- Restart f- and x-engine services, as in standard procedure.
- lwacalim[xx] came up automatically (?)
  - Verify that lustre is up and visible from cal-im server: `lfs df -h /lustre`
  - Restart data recorders, as in standard procedure.
  - Bad shutdown may leave files at lwacalim[xx]:/fast/pipeline/temp/*. Clear them, and restart services.
  - Beamformers may have a port collision due to new solar dynamic spectrum feature.
  - Check that network interfaces are up and correct with `ip -br address`
  - Set [MTU to support](https://github.com/ovro-lwa/lwa-issues/issues/641#issuecomment-4077702047) jumbo x-engine packets (9000)
- Start slurmd on cal-im servers with "sudo systemctl start slurmd.service"
- Check that cronjobs are running as specificed under pipeline@lwacalim10.
- Lustre
  - Verify that 40G network interfaces are working on all lwastor[xx] servers
  - Check /etc/modprob/lnet.conf and verify that it has names set up correctly. 40 Gb interfaces are on 10.41.*.*.
  - Verify that client service on lwastor[xx] servers is working with "systemctl status lustre"
  - Verify state of OSTs is "FULL" or "IDL" with "sudo lctl get_param osc.lstore-OST000?-osc-*.state"
  - Verify that all OSTs show up with "lfs df -h /lustre". It should include MDT0000, OST00000 - OST0017 (hex-based numbering). If there is a gap, then a server may not be connected.
  - Check that `/lustre` is mounted on each of lwacalim[00-10]
- Check time stamps on recorded visibility files
  - An offset in time stamps may occur and complicate analysis.
  - NTP server on cal-im may not be running automatically. Check that (see github issue).
  - A reprogram of SNAPs, restart of x-engines, and restart of DRs may resolve this.

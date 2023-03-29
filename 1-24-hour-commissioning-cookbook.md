Here we share tips and snippets re 24-hour commissioning run.

### Disk quota exceeded in my home directory???
Quota is 3 GB per user. Run
```
du -sh .
```
from your home directory to see your current usage. To list directory by size, run
```
du -hs -- * .[^.]*
```
Consult your package manager's docs for reconfiguring/moving/cleaning its package cache/environments, etc. Codes and environments should live under `/opt/devel/<your_username>`. Data files should live under `/data0x/`. For a quick fix, first moving a big directory to `/opt/devel/<your-user-name>` and then [symbolic linking](https://www.cyberciti.biz/faq/creating-soft-link-or-symbolic-link/) it to its original location work well enough.

### Script to access autocorrelations using casacore-tables

```
def read_metadata(msname):
    with tbl.table(msname, readonly=True) as t:
        uvw    = t.getcol('UVW')
        times  = t.getcol('TIME')
        ntimes = len(np.unique(times))

        freqs  = get_ms_freqs(t)
        nfreqs = len(freqs)

        Nbl = int(uvw.shape[0]/ntimes)

        ant1 = (t.getcol('ANTENNA1')).reshape(ntimes,-1)[0]
        ant2 = (t.getcol('ANTENNA2')).reshape(ntimes,-1)[0]
        nants = len(np.unique(ant1))

    return np.unique(times), ntimes, freqs, nfreqs, uvw.reshape(ntimes,-1,3), Nbl, ant1, ant2, nants
```

```
def read_datacolumn(msname,datacolumn,ntimes,nfreqs,Nbl,startrow):
    with tbl.table(msname, readonly=True) as t:
        if datacolumn=='FLAG':
            data = np.zeros((ntimes,Nbl,nfreqs,4),dtype=np.int8)
        else:
            data = np.zeros((ntimes,Nbl,nfreqs,4),dtype=complex)

        for i in trange(ntimes,desc='Reading MS',unit='integrations',total=ntimes):
            data[i,:,:,:] = t.getcol(datacolumn,startrow,nrow=Nbl)

    return data
```
I had to call this function each time for each auto-correlation. So I send in an autocorrelations as

```for k in range(352):`
    auto_desired = np.where(ant1==ant2)[0][k]
    full_data_set = []
    for i in range(len(fulldayrun_path13)):
                                      full_data_set.append(read_datacolumn(fulldayrun_path13[i],'DATA',ntimes,nfreqs,1,auto_desired))
```
`
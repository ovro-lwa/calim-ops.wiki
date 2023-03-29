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
The means that one of the lustre object storage targets (zfs pools) is having issues and lustre has marked it read-only. Follow the following steps:

1. Log onto a calim node and do a `lfs df -h`. Degraded OSTs will have a `D` at the end of their entry. Sometimes multiple OSTs can be degraded at the same time.
2. Figure out which storage node the degraded OST belongs to. `lwastor00` hosts the MDT. `lwastor01` hosts `OST0000` to `OST0002`, `lwastor02` hosts `OST0003` to `OST0005` etc. In other words, `lwastor[01-08]` host 3 OSTs each.
3. Log onto the problem node from `lwamaas`. Do a `dmesg -T` to see recent errors.
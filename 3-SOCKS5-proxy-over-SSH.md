# Dynamic tunnel
Run something like (with the SSH config that gives you access to lwacalimhead)
```
ssh -N -D 8157 <username>@lwacalimhead
```

Nothing will return, the command will hang. This will set up a SOCKS5 proxy on your computer at port 8157 that proxies traffic trough `lwacalimhead`. Ctrl-C will terminate the proxy.

# Set up your browser to use SOCKS5 proxy
## Chrome
- Find "Proxy SwitchyOmega" [https://chromewebstore.google.com/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif](https://chromewebstore.google.com/detail/proxy-switchyomega/padekgcemlokbadohgkifijomclgjgif).

- Install. Open the options page for the extension.

- Click on "New profile...". Call the profile name "ovro-lwa-socks" or something, choose "PAC Profile", click next.

- In the PAC script section, enter

```
function FindProxyForURL(url, host) {
    if (shExpMatch(url, "*mcs.pvt*")) return 'SOCKS5 localhost:8157';
    if (shExpMatch(url, "*lwacalim.internal*")) return 'SOCKS5 localhost:8157';
    if (shExpMatch(url, "*lwa.pvt*")) return 'SOCKS5 localhost:8157';
    return 'DIRECT';
}
```
- Click on "Apply changes" button on the left.

- On the Chrome toolbar, choose SwitchyOmega and select the `ovro-lwa-socks` profile to activate it.

This sets up the extension to proxy all URLs for domain `*mcs.pvt` and `lwacalim.internal` through the SSH SOCKS5 proxy listening at `localhost:8157`. You can fiddle around to set up your own rules as well.

Say, to find the dashboard, use the URL `http://lwacalim10.mcs.pvt:5006`.
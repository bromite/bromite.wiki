## Privacy-sensitive information

There are 2 private details that will leak in default Chromium through webRTC:
1. your actual IP address even if using a [Proxy](https://github.com/bromite/bromite/wiki/ProxyConfiguration)
2. your LAN address (in regular tabs or custom intent tabs)

You can verify this using a website like: https://ip8.com/webrtc-test

## Bromite configuration

(1) and (2) are mitigated in Bromite by using the `Disable non-proxied UDP` hard-coded configuration.
(2) could be mitigated by using the `Use the default public interface only` configuration but it would not cover (1).

The desktop version of Chromium has options to control webRTC (and also disable it) however the Android version (which Bromite uses) does not, thus configuration cannot currently be changed by the user.

## Configuration internals
WebRTC in Chromium/Bromite supports the following internal configuration:

Setting | Effect 
--- | ---
`Use the default public interface only` | Send webRTC traffic via the default public network adapter to the Internet (or the VPN network adapter if connected to a VPN).
`Use the default public interface and private interface` | Same as above but also allow webRTC traffic through the default private interface to your local network (LAN) as well.
`Disable non-proxied UDP (force proxy)` | Force the use of a proxy, and only allow WebRTC traffic over UDP proxies. This will effectively disable WebRTC communication for most users (depending on UDP proxy usage).

From https://github.com/aghorler/WebRTC-Leak-Prevent/blob/master/DOCUMENTATION.md

# History

* supported since version 69
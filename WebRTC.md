WebRTC in Chromium/Bromite supports the following configuration:

Setting | Effect 
--- | ---
`Use the default public interface only` | Send webRTC traffic via the default public network adapter to the Internet (or the VPN network adapter if connected to a VPN).
`Use the default public interface and private interface` | Same as above but also allow webRTC traffic through the default private interface to your local network (LAN) as well.
`Disable non-proxied UDP (force proxy)` | Force the use of a proxy, and only allow WebRTC traffic over UDP proxies. This will effectively disable WebRTC communication for most users (depending on UDP proxy usage).

From https://github.com/aghorler/WebRTC-Leak-Prevent/blob/master/DOCUMENTATION.md

## Bromite configuration

Bromite uses a hard-coded setting of `Disable non-proxied UDP` for all webRTC traffic (including custom tabs); this unfortunately means that webRTC communication will not work for most users (depends on UDP proxy usage).
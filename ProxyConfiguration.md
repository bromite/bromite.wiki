Since [release 71.0.3578.88](https://github.com/bromite/bromite/releases/tag/71.0.3578.88) it is possible to fully configure proxies used by Bromite.

The user-specified proxy configuration in Bromite takes precedence over the Android system proxy configuration, if any.

The proxy configuration page is available under Settings -> Privacy -> Proxy configuration, or directly by visiting the `chrome://proxy` URL.

<img src="https://github.com/bromite/bromite/wiki/images/proxy_configuration.png" width="400"/>

The proxy lists must be specified in [PAC format](https://developer.mozilla.org/en-US/docs/Web/HTTP/Proxy_servers_and_tunneling/Proxy_Auto-Configuration_(PAC)_file#Description).

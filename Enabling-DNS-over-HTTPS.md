Since [release 67.0.3396.88](https://github.com/bromite/bromite/releases/tag/67.0.3396.88) it is possible to enable [DNS-over-HTTPS](https://en.wikipedia.org/wiki/DNS_over_HTTPS).

This feature is disabled by default.

The flag is available under `chrome://flags`, as per screenshots:

<img src="https://github.com/bromite/bromite/wiki/images/chrome_flags.png" width="400"/>

<img src="https://github.com/bromite/bromite/wiki/images/doh_flag.png" width="400"/>

# Verify

You can verify your current active DNS settings with:

https://www.dnsleaktest.com

# Limitations

* DNS-over-HTTPS does not work when using a custom [proxy configuration](./ProxyConfiguration)
* DNS-over-HTTPS will automatically fallback to regular DNS queries in case of failures; this is disabled starting from version `73.0.3683.79`
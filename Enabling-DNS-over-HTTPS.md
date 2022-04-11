See https://www.bromite.org/doh

# DNS internals

Some notes about how DNS works internally in Chromium/Bromite.

* Chromium/Bromite will start up with the system DNS configured as DNS provider
* under some circumstances (e.g. `/system/etc/hosts` file permissions broken) the DNS client `system_config_` might never be set by `SetSystemConfig`, and in such cases browser will be in an inconsistent state because DoH initialisation will not succeed without a valid system DNS configuration (see `DnsClient::BuildEffectiveConfig()` which returns early in case there is no system configuration)
* the inconsistent state (browser running without ever seeing a valid system DNS configuration) persists until browser is restarted; queries will actually succeed because Android's DNS is used anyways as a fallback

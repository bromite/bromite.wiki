# Bromite AdBlock engine

Since v77 Bromite uses [Chromium subresource filter](https://github.com/chromium/chromium/tree/master/components/subresource_filter) with the full filter lists mentioned in the README.

This engine does not currently support CSS rules.

## Update mechanism

The Bromite AdBlock Update Service checks at startup (after 5 seconds) and periodically (every 2 weeks) if new Bromite filters are published; if no new filters are available (checked via `Last-Modified` header) then update is skipped.

Filters are downloaded from https://www.bromite.org/filters/ and they are published via https://github.com/bromite/filters

## Original Bromite AdBlock engine
The ad-blocking engine of Bromite till v76 was an improved version of the original engine of [NoChromo](https://forum.xda-developers.com/android/apps-games/app-nochromo-wild-browser-appears-t3130776), which is a very simple ad-blocking engine if compared to the others available.

This engine is still used for the [SystemWebView](https://github.com/bromite/bromite/wiki/Installing-SystemWebView).

# List of other ad-blocking engines used in Chromium-based browsers

* [Chromium subresource filter](https://github.com/chromium/chromium/tree/master/components/subresource_filter) (an expansion of the safe-browsing feature, working with whitelists, see also [release news](https://chromereleases.googleblog.com/2018/01/chrome-for-android-update.html))
* [SWE WebRefiner](https://webtech-devx.qualcomm.com/swe/docs/articles/en/web-refiner.html)
* [Brave's net/blockers engine](https://github.com/brave/browser-android-tabs/tree/ae7ca29d582c1e6efe120936d9cbeec9aaa0cc9a/chrome/browser/net/blockers)
* [Falkon's engine](https://github.com/KDE/falkon/tree/master/src/lib/adblock)

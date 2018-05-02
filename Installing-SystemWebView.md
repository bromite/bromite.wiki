The idea of installing Bromite's WebView is to have all apps (and Android itself) use Bromite's features as well.

**BEWARE:** this is not an officially supported procedure, it may or may not work. Be prepared to restore original SystemWebView if something goes wrong. Part of this page is based on https://www.chromium.org/developers/androidwebview/android-webview-beta

Latest version of Bromite SystemWebView can be found [here](https://www.bromite.org/system_web_view), other versions are in [Releases](https://github.com/bromite/bromite/releases)). The package name is the same as the one of Chromium's SystemWebView because otherwise Android would not allow using it.
Once installed Bromite's SystemWebView you can select it as a WebView provider.

# With root

To change WebView Provider, first enable Android developers options and then change the WebView Implementation:

* choose Developer options
* select WebView implementation (see figure; you will see a Chromium WebView there)
<img src="https://www.chromium.org/_/rsrc/1484162575530/developers/androidwebview/android-webview-beta/screen.png" width="300"/>

# Without root

Use [Debloater](https://forum.xda-developers.com/android/software/debloater-remove-carrier-bloat-t2998294) to freeze Google's WebView on a non-rooted device, then install Bromite's WebView.
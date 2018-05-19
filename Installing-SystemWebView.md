The idea of installing Bromite's WebView is to have all apps (and Android itself) use Bromite's features as well.

**BEWARE:** this is not an officially supported procedure, it may or may not work. Be prepared to restore original SystemWebView if something goes wrong.

Part of these instructions are based on https://www.chromium.org/developers/androidwebview/android-webview-beta

Latest version of Bromite SystemWebView can be found [here](https://www.bromite.org/system_web_view), other versions are in [Releases](https://github.com/bromite/bromite/releases)). The package name is the same as the one of Chromium's SystemWebView because otherwise Android would not allow using it.
Once installed Bromite's SystemWebView you can select it as a WebView provider.

# With root or TWRP

* go to the webview folder `/system/app/webview`
* cut the `webview.apk` file and store it on your SD card for backup purposes
* copy the Bromite SystemWebview apk there
* reboot phone
* install Bromite webview apk (no conflicts will be shown now)

The apps that need the webview will crash if you do not install the apk after rebooting.

# Without root

* on Windows you can use [Debloater](https://forum.xda-developers.com/android/software/debloater-remove-carrier-bloat-t2998294) to freeze Google's WebView on a non-rooted device, then install Bromite's WebView.

# Verifying

You can verify that Bromite's SystemWebView is being used with an app like [WebView Test](https://play.google.com/store/apps/details?id=com.snc.test.webview2&hl=en_US)
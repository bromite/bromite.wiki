The idea of installing Bromite's WebView is to have all apps (and Android itself) use Bromite's features as well.

**BEWARE:** this is not an officially supported procedure, it may or may not work. Be prepared to restore original SystemWebView if something goes wrong.

Latest version of Bromite SystemWebView can be found [here](https://www.bromite.org/system_web_view), other versions are in [Releases](https://github.com/bromite/bromite/releases).

# About the package name

Once installed Bromite's SystemWebView you can select it as a WebView provider (on rooted devices).
Changing the package name does not make installation easier/possible; see [bug 492514](https://bugs.chromium.org/p/chromium/issues/detail?id=492514) for details.

The default package name is `com.android.webview`.

# Installation with root or TWRP

* go to the webview folder `/system/app/webview`
* cut the `webview.apk` file and store it on your SD card for backup purposes
* copy the Bromite SystemWebview apk there
* reboot phone
* install Bromite webview apk (no conflicts will be shown now)

The apps that need the webview will crash if you do not install the apk after rebooting.

# Installation without root

Quoting [this 25 Jan 2018 post from a Chromium dev](https://groups.google.com/a/chromium.org/d/msg/android-webview-dev/apA8HXJpGr0/gqAaDdCyAQAJ):
> if you find a way to replace the WebView on a real
device without root and without reflashing it with a custom system image,
that would be a serious security bug that we would need to fix. There's
intentionally no way to do this: on a regular "user" build of android (as
opposed to the userdebug/eng variants) all WebView implementation packages
must be listed in the system image's configuration and each one must either
be preinstalled in the system image, or signed with a specifically
designated key, to be permitted.
>

Current suggested approach:
* on Windows you can use [Debloater](https://forum.xda-developers.com/android/software/debloater-remove-carrier-bloat-t2998294) to freeze Google's WebView on a non-rooted device, then install Bromite's WebView.

# Use via MonoChrome

If you have Nougat and above you can install the MonoChrome build which includes a SystemWebView provider; on non-rooted devices the WebView will not be select-able.

# Verifying installation

You can verify that Bromite's SystemWebView is being used with an app like [WebView Test](https://play.google.com/store/apps/details?id=com.snc.test.webview2&hl=en_US)

# Troubleshooting

If you get an error `couldn't find "libwebviewchromium.so"`:
```
06-21 22:15:19.531 E/WebViewFactory(9456): Caused by: java.lang.UnsatisfiedLinkError: dalvik.system.PathClassLoader[DexPathList[[zip file "/system/app/webview/webview.apk"],nativeLibraryDirectories=[/system/app/webview/lib/arm64, /system/app/webview/webview.apk!/lib/arm64-v8a, /system/lib64, /system/vendor/lib64, /system/lib64, /system/vendor/lib64]]] couldn't find "libwebviewchromium.so"
```

Then you can follow these steps to fix it:
* using `apktool` open the SystemWebView apk and extract `libwebviewchromium.so` from `/lib/arm64-v8a` (for 64-bit devices only)
* using a file explorer with root access make sure the directory `/system/app/webview/lib/arm64/` exists
* place the copied `libwebviewchromium.so` inside such directory
* finally, delete the stock SystemWebView of your ROM (some devices besides having the apk may contain a directory called `oat`, which also needs to be deleted)
* paste the new Bromite SystemWebView in place
* reboot and verify that installation was successful

# Chromium related pages
* [WebView Beta](https://www.chromium.org/developers/androidwebview/android-webview-beta)
* [Official instructions to install a (Chromium) SystemWebView](https://www.chromium.org/developers/how-tos/build-instructions-android-webview#TOC-Installing-onto-the-device)
* [Android system Webview installed but not used by apps](https://android.stackexchange.com/a/139415)
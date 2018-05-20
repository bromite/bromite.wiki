
Multiple Chrome APK Targets

The Google Play Store allows apps to send customized .apk files depending on the version of Android running on a device. Chrome uses this feature to target 3 different versions using 3 different ninja targets:
chrome_public_apk (ChromePublic.apk)
minSdkVersion=16 (Jelly Bean).
Stores libchrome.so compressed within the APK.
Uses Crazy Linker.
Shipped only for Android < 21, but still works fine on Android >= 21.
chrome_modern_public_apk (ChromeModernPublic.apk)
minSdkVersion=21 (Lollipop).
Uses Crazy Linker.
Stores libchrome.so uncompressed within the APK.
This APK is bigger, but the installation size is smaller since there is no need to extract the .so file.
monochrome_public_apk (MonochromePublic.apk)
minSdkVersion=24 (Nougat).
Contains both WebView and Chrome within the same APK.
This APK is even bigger, but much smaller than SystemWebView.apk + ChromePublic.apk.
Stores libchrome.so uncompressed within the APK.
Does not use Crazy Linker (WebView requires system linker).
But system linker supports crazy linker features now anyways.
Note: These instructions use chrome_public_apk, but either of the other two targets can be substituted.
Note: These targets are actually the open-source equivalents to the closed-source targets that get shipped to the Play Store.


https://chromium.googlesource.com/chromium/src/+/lkcr/docs/android_build_instructions.md#Multiple-Chrome-APK-Targets

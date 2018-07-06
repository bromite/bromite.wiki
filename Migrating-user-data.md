It is possible to migrate user data (bookmarks etc) from Chrome/Chromium/older Bromite to a different version of Bromite.

**DISCLAIMER:** there are no guarantees that this procedure will always work, this is not an officially supported operation and sometimes there might be breaking changes in the data files' format that prevent this from being possible at all.

# With root

To copy history, bookmarks etc from Chrome you need to copy some files (do this before uninstalling the original browser) into the new installation paths.

These instructions can be followed: 
https://android.stackexchange.com/questions/85176/how-to-export-bookmarks-from-chrome-in-android

Go to the directory _/data/data/com.bromite.bromite/app_chrome/Default/_ and copy the files `bookmarks`, `bookmarks.bak`, `History`, `Visited Links`, `Favicons`, `Cookies`, `Top Sites` to some other backup location.

To copy the open tabs these instructions can be followed: https://android.stackexchange.com/questions/56635/how-can-i-export-the-list-of-open-chrome-tabs

You need to copy the folder `app_tabs` from `/data/data/com.bromite.bromite/` to a backup location.

After having uninstalled the old version of Bromite (you can keep Chrome or Chromium installed) then proceed to install the new version and run the new browser once for the folder structure to be generated; afterwards you can paste the old files (that you copied in the backup location) in the correct folders.

# Without root

You can reproduce the same steps by using the Android backup functionality as explained in: https://blog.shvetsov.com/2013/02/access-android-app-data-without-root.html
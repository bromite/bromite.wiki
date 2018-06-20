# Downloads do not complete
This issue is not a Bromite issue but a Chromium issue; the parallel downloads feature was added in this [Chromium commit](https://chromium-review.googlesource.com/c/chromium/src/+/812472/) and it might make downloads not work properly on some class of devices (interruption at 66% etc).

You might want to disable the feature (enabled by default) by selecting Disabled in this chrome://flags page:

<img alt="parallel downloads screenshot" src="https://i2.wp.com/beebom.com/wp-content/uploads/2017/12/chrome-parallel-1.jpeg" />
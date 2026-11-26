## be-host-native apps work on every platform be-host supports from one compile target

ID: abpnas · When: be-host-native apps · Certain: yes

By building an app to a be-host-native app package, you automatically support every platform be-host supports. If done well, you should only have to validate your app on one platform (though across a variety of screen sizes, input modes, and GPUs) and be confident that it will work to the same quality level on all of them. iOS is an exception here, the quality level of be-host-native apps will necessarily be slightly reduced due to app store rules.

## be3 SDKs let your code easily compile to every native platform be-host supports

ID: fo5hai · When: platform-native apps · Certain: yes

By building an app using a be3 SDK, you can easily compile your app as a be-host-native app as well as a platform-native app on every platform be-host supports. Some platforms may require minor changes to your setup code to support. Platform-specific code or nonportable code you write yourself does not count here. If done well, assuming your app has no platform-specific or nonportable code of its own, you should only have to validate your app on one platform (though across a variety of screen sizes, input modes, and GPUs) and be confident that it will work to the same quality level on all of them.

In order to debug baresip related issues, in baresip Settings check `Debug` and (if the issue is related to SIP request/replies) `SIP Trace`. Then on your Android device, enable developer mode and in Developer Options, enable USB Debugging.

On your Linux device (I don't know anything about Windows or macOS), install `adb` (Android Debug Bridge) package.

Connect your Android device to your Linux device using USB cable or WiFi.

You can then view baresip app related debug messages and, if `SIP Trace` is enabled, SIP requests/replies with command

`adb shell 'logcat --pid=$(pidof -s <package name>)'`

where <package name> is `com.tutpro.baresip` or `com.tutpro.baresip.plus`, or with command

`adb logcat | grep Baresip`

If you have Android Studio NDK bundle installed and the crash happens in native code, you can get stack trace with command

`adb logcat | /opt/Android/ndk/<ndk version>/prebuilt/linux-x86_64/bin/ndk-stack -sym /usr/src/baresip-studio/app/build/intermediates/cxx/Debug/<random string>/obj/arm64-v8a/`


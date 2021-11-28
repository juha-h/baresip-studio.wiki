In order to debug baresip related issues, in baresip Settings check Debug and (if needed) SIP Trace. Then in your Android device, enable developer mode and in Developer Options, enable USB Debugging.

After connecting your Android device to your Linux device, you can view baresip related debug messages and, if enabled, SIP requests/replies with command

`adb logcat | grep Baresip`

If you experience a crash, try to find its cause and backtrace with command

`adb logcat | grep com.tutpro.baresip`

or, if you have Android Studio NDK bundle installed and the crash happens in native code, you can get stack trace with command

`adb logcat | /opt/Android/ndk/<ndk version>/prebuilt/linux-x86_64/bin/ndk-stack -sym /usr/src/baresip-studio/app/build/intermediates/cmake/debug/obj/arm64-v8a`

Currently `baresip` and `baresip+` apps listen for these broadcast intent actions:

* com.tutpro.baresip.[plus.]REGISTER
* com.tutpro.baresip.[plus.]UNREGISTER
* com.tutpro.baresip.[plus.]QUIT

In REGISTER and UNREGISTER actions, AoR of the account is given as value of string extra `aor`.

Examples:

Linux shell commands
```
$ adb shell am broadcast -a com.tutpro.baresip.REGISTER -p com.tutpro.baresip \
      --es aor foo@test.tutpro.com
$ adb shell am broadcast -a com.tutpro.baresip.plus.UNREGISTER -p com.tutpro.baresip.plus \
      --es aor bar@test.tutpro.com
$ adb shell am broadcast -a com.tutpro.baresip.QUIT -p com.tutpro.baresip
```
Tasker Send Intent values
```
Action: com.tutpro.baresip.[UN]REGISTER
Extra: aor:foo@test.tutpro.com
Package: com.tutpro.baresip

Action: com.tutpro.baresip.QUIT
Package: com.tutpro.baresip
```
It is also possible to start baresip[+] from other apps like this:
```
val intent = Intent(Intent.ACTION_MAIN)
intent.setComponent(
    ComponentName(
        "com.tutpro.baresip[.plus]",
        "com.tutpro.baresip[.plus].MainActivity"
    )
)
startActivity(intent)
```

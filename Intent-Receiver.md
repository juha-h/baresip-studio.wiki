Currently `baresip` and `baresip+` apps listen for these two broadcast intent actions to register and un-register accounts:

* com.tutpro.baresip.[plus.]REGISTER
* com.tutpro.baresip.[plus.]UNREGISTER

AoR of the account is given as value of string extra `aor`.

Examples:

Linux shell commands
```
$ adb shell am broadcast -a com.tutpro.baresip.REGISTER -p com.tutpro.baresip \
      --es aor foo@test.tutpro.com
$ adb shell am broadcast -a com.tutpro.baresip.plus.UNREGISTER -p com.tutpro.baresip.plus \
      --es aor bar@test.tutpro.com
```
Tasker Send Intent values
```
Action: com.tutpro.baresip.REGISTER (/ UNREGISTER)
Extra: aor:foo@test.tutpro.com
Package: com.tutpro.baresip
```


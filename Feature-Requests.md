* Add possibility to create a new account by copying most of the account configuration from an existing account.
* Allow change of account's SIP URI. _Is not supported by baresip lib._
* Support double-tab word selection in new message text.
* Allow enabling/disabling a video direction when call is placed/answered and during call.
* Allow enabling/disabling selfview during call.
* Add support for other SIP MESSAGE media types than the current "text/plain".
* Add support for WebSocket outbound URI ws[s]://www.example.com:[port][/path].
_Would need to added to baresip lib first._
* Activate (register) an account only when device is connected to given WiFI SSDI(s)
* Activate (register) an account only when device is using VPN
* Import/Export of Call log and SMS/MMS records. _I have not found any standard format for such information._
* Stop/start baresip when switching Android users.
* Allow restoring of backup made using baresip with baresip+.
_Can't be implemented, because backup files include objects from incompatible Kotlin classes_
* Make is possible to turn recording on/off during call.
* Embed Tailscale's tsnet to baresip app. _Would need to added to baresip lib first._
* Implement thumb friendly screen layouts. _Don't know what exactly is means._







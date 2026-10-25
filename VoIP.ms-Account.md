On baresip `Accounts` page, add a new account with `SIP URI of New Account` field `<username>@<servername>`, where `<username>` is either your voip.ms SIP Main Username or Sub Account Username and `<servername>` is the voip.ms server you want to use, for example, amsterdam1.voip.ms.

On `Account` page you can then optionally give the baresip account a `Nickname`.  You can also optionally give a `Display Name`, which usually is your name or company name.

`Authentication Username` field can be left blank, since its value defaults to `<username>`. To `Authentication Password` field enter the password associated with your voip.ms SIP Main username or Sub Account Username.

To `SIP URI of Proxy Server` field enter `<servername>;transport=<transport>`, where `<transport>` is `udp`, `tcp`, or `tls` (recommended).

Turn on `Register` switch.

For `Media Encryption` select SRTP-MAND and make sure that your voip.ms Main or Sub Account has Advanced setting `Encrypted SIP Traffic` enabled.

If your voip.ms account has voicemail, you can access it by touching voicemail icon on baresip app's main page after you have entered `*97@<servername>` to `Voicemmail URI` field.

_I don't have a voip.ms account.  Please report if you find errors in these instructions._


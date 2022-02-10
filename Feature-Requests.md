* Allow restoring of backup made using baresip with baresip+.
_Can't be implemented, because baresip backup includes objects from Kotlin classes that are local to baresip app._
* Give baresip access to Android contacts. _There is a few possible approaches: (1) User chooses to use either baresip contacts or Android contacts. (2) Integrate Android contacts to baresip contacts. (3) In Contacts activity, add a menu option to see Android contact list instead of baresip contact list. Regarding (1), each Android contact can have several tel and SIP URIs.  This would introduce extra selection step (URI selection) to calling or sending of message. Android contacts stored in device storage would not be visible to baresip. At present, there is no Android app available in F-Droid that supports adding of SIP URIs to contacts. Regarding (2), it would be messy in baresip to dynamically follow changes in Android contacts and to decide what to do when baresip and Android contact share the same name.  And as in (1), extra selection step would be needed in calling or sending of message. Regarding (3), it is the approach worth exploring further.  In the meanwhile the same effect can be achieved by selecting baresip app when making a call from Android contacts app._
* Allow enabling/disabling a video direction when call is placed/answered and during call.
* Allow enabling/disabling selfview during call.




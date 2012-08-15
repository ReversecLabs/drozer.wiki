Mercury operates in two parts: the client component which is executed on the user’s computer and the server/agent which is installed on an Android device or emulator. Communications between the client and server take place using a defined XML structure that works on requests and responses

![Mercury client/server overview](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTWVyY3VyeSBjbGllbnQvc2VydmVyIG92ZXJ2aWV3CgoKQwAUBVwgKG9uXCBQQyktPlMAHwUACwdkZXZpY2UpOiBYTUwgUmVxdWVzdAoKAA8ULT5BbmRyb2lkOiBQZXJmb3JtcyBhY3Rpb24KABIHAEMYR2V0cyByZXN1bABCGQCBFhAAgQgIc3BvbnNl&s=modern-blue)

The Mercury server/agent installed on the Android device only requires a single permission, the INTERNET
permission, to be granted. This ensures that the server require as little privileges as possible when performing its tasks. The INTERNET permission is required so that the application can communicate with the client software using socket connections.

More about the client can be read [here](https://github.com/mwrlabs/mercury/wiki/Client-design)

More about the server/agent can be read [here](https://github.com/mwrlabs/mercury/wiki/Server-design)

More about the communication protocol can be read [here](https://github.com/mwrlabs/mercury/wiki/Communication-Protocol-Design)
Welcome to the RoSharp wiki!

## Authentication
Most APIs require authentication. RoSharp handles this in the form of `Session` objects. The following uses the ROBLOSECURITY token to log in to Roblox.
```cs
string code = "<roblosecurity code here>";

Session session = new Session();
await Session.LoginAsync(code);
```
It is not recommended to store ROBLOSECURITY codes directly in the source.
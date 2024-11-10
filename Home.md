Welcome to the RoSharp wiki!

## Error catching
The below code is sample code and does not use proper error catching methods. Note that Roblox's API can fail for various reasons and try/catch statements should be used to account for this.

## Authentication
Most APIs require authentication. RoSharp handles this in the form of `Session` objects. The following uses the ROBLOSECURITY token to log in to Roblox.
```cs
string code = "<roblosecurity code here>";

Session session = new Session();
await Session.LoginAsync(code);

// If successful, the session is now logged in and can be used for API that requires authentication.
Console.WriteLine(session.API.User.Username); // Print the name of the user that is authenticated.
```
It is not recommended to store ROBLOSECURITY codes directly in the source.

## Get User Information
```cs
User user = User.FromId(userIdHere, sessionHere);
// OR
User user = User.FromUsername(usernameHere, sessionHere);

Console.WriteLine(user.Username);
```

## Groups
```cs
// Get Group information
Group group = Group.FromId(groupIdHere, sessionHere);
Console.WriteLine(group.Name);

// Get user's role in a group
Role? userRole = group.MemberManager.GetRoleInGroup(userObjectHere); // Object can be substituted for ID and/or username.
if (role != null)
{
    Console.WriteLine(role.Name);
}

// Set user's role in group
group.MemberManager.SetRankAsync(userObjectHere, roleObjectHere); // Objects can be substituted for UserId/Username and Role name/ID.
```
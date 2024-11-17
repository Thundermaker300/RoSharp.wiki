Welcome to the RoSharp wiki!

## Disclaimer
The code samples present on this wiki are meant to show how the RoSharp framework is used. This wiki has various shortcomings in the actual coding environment, such as error catching. Roblox's API can fail for various reasons, including outages, too many requests, etc. The samples provided on this wiki are **samples**, and do not account for these occurrences -- in other words, you should write your code expecting it to fail.

## Authentication
Most APIs require authentication. RoSharp handles this in the form of `Session` objects. The following uses the ROBLOSECURITY token to log in to Roblox.
```cs
string code = "<roblosecurity code here>";

Session session = new Session();
await Session.LoginAsync(code);

// If successful, the session is now logged in and can be used for API that requires authentication.
Console.WriteLine(session.API.User.Username); // Print the name of the user that is authenticated.
```
It is not recommended to store ROBLOSECURITY codes directly in the source, especially if your code will eventually be public to anyone other than yourself. Please keep this in mind and keep your ROBLOSECURITY code in a safe place.
> [!TIP]
> Does your program only authenticate one user? Check out [Global Sessions](https://github.com/Thundermaker300/RoSharp/wiki/Global-Sessions).

## Caching
RoSharp uses an internal caching system for most APIs, which means that the API will not update once it is initially accessed. To counter this, the APIs that perform this caching behavior all have a `RefreshAsync()` method that will force all API within the class to be refreshed. This should not cause a problem, however keep in mind that the API will need to be refreshed if a different person or program is modifying data on the Roblox website.

## Get User Information
```cs
// Authentication is optional for this example and the session does not need to be provided. However, not all information is available to an unauthorized viewer.

User user = await User.FromId(userIdHere, sessionHere);
// OR
User user = await User.FromUsername(usernameHere, sessionHere);

Console.WriteLine(user.Username);
```

## Groups
```cs
// Get Group information
Group group = await Group.FromId(groupIdHere, sessionHere);
Console.WriteLine(group.Name);

// Get the member manager for the below examples
MemberManager members = await group.GetMemberManagerAsync();

// Get user's role in a group
Role? userRole = await members.GetRoleInGroupAsync(userObjectHere); // Object can be substituted for ID and/or username.
if (role != null)
{
    Console.WriteLine(role.Name);
}

// Set user's role in group
await members.SetRankAsync(userObjectHere, roleObjectHere); // Objects can be substituted for UserId/Username and Role name/ID.
```
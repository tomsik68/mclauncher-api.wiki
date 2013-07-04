=== Introduction ===
The new launcher allows users to save more profiles. As you may have suspected, it uses JSON to save your profiles. This file is in .minecraft/launcher_profiles.json.
=== What's in the file ===
This is my contents of the file. Sensitive values are replaced by blahblahblah.
{{{
{
  "profiles": {
    "(Default)": {
      "authentication": {
        "username": "Tomsik68@gmail.com",
        "accessToken": "blahblahblah",
        "uuid": "blahblahblah",
        "displayName": "Tomsik68"
      },
      "name": "(Default)"
    }
  },
  "selectedProfile": "(Default)",
  "clientToken": "blahblahblah"
}
}}}
* selectedProfile = Lastly used profile in the launcher
* clientToken = UUID of this client. It's unique for every minecraft instance
* profiles = section that includes all profiles saved in the client
* authentication = login information about the user
* name = name of the profile displayed in launcher
* displayName = Name which is used in-game. Launcher will also use this in the welcome message
* accessToken = Last session ID. Replacement for password.
* uuid = Player-unique id.
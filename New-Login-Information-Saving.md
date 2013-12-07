### Introduction
The new launcher allows users to save more profiles. As you may have suspected, it uses JSON to save your profiles. This file is in .minecraft/launcher_profiles.json.
### What's in the file
This is first part of the file:

    {
        "profiles": {
            "(Default)": {
                "name": "(Default)",
                "gameDir": "/home/user/.minecraft",
                "lastVersionId":"1.6.4",
                "javaDir": "/usr/bin/java",
                "javaArgs": "-Xmx3G -Xms1G",
                "resolution": {
                    "width": 1920,
                    "height": 1080
                },
                "allowedReleaseTypes": ["snapshot","old-beta","old-alpha","release"],
                "playerUUID":"blahblahblah",
                "useHopperCrashService": false,
                "launcherVisibilityOnGameClose":"hide launcher and re-open when game closes"
            }
        },
        "selectedProfile": "(Default)",
        "clientToken": "blahblahblah"
        "authenticationDatabase": {} // continues below
    }


---
#### Nodes in the file
|Node name|Value Type|Description|
|:-------|:---------:|:---------|
|profiles|MAP|Information about profiles|
|selectedProfile|STRING|Name of recently selected profile|
|clientToken|STRING|UUID generated on first run of the launcher, unique for each machine|
|authenticationDatabase|MAP|Stores authentication information(continues below)|

#### Profile properties
This table describes structure of one profile in `profiles` node.

|Node name|Value Type|Description|
|:-------|:---------:|:---------|
|name|STRING|Name of this profile|
|gameDir|STRING|Selected minecraft directory|
|lastVersionId|STRING|Last version played using this profile|
|javaDir|STRING|Java directory(e.g. C:\Program Files\java\jre\bin)|
|javaArgs|STRING|Additional arguments for the java process|
|resolution|MAP|Resolution of minecraft game window (contains nodes `width` and `height`)|
|allowedReleaseTypes|ARRAY|Versions that can show in the version list(all acceptable values are in the example above)|
|playerUUID|STRING|UUID of player associated with this profile|
|useHopperCrashService|BOOLEAN|Whether to report errors to Mojang|
|launcherVisibilityOnGameClose|STRING|How should launcher behave when you close the game(check below)|

##### Launcher visibility rules

These are all values you can find in `launcherVisibilityOnGameClose` node described above:
1. "hide launcher and re-open when game closes"
2. "close launcher when game starts"
3. "keep the launcher open"

#### Authentication database
Let's start by JSON example:

    "player-uuid": {
        "username": "tomsik68@gmail.com",
        "accessToken": "accessToken",
        "userid": "user-id",
        "uuid": "player-uuid",
        "displayName": "Tomsik68"
    }

These values are false, they're just made up to complete the example :)

Let's make a table again!(yeah, markdown...). Value type for all these nodes is string, so I'm not putting it down...

|Node name|Description|
|:-------|:---------|
|username|Username of mojang/minecraft account|
|accessToken|Lastly used session ID|
|userid|Usage unknown, probably mojang account ID|
|uuid|UUID of player(minecraft-related)|
|displayName|This is how you see the authentication profile in launcher|

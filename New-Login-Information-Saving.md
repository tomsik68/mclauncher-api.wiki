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
* profiles - Map, where name of profile is mapped against information about that profile
* selectedProfile - Name of recently selected profile
* clientToken - UUID generated on first run of the launcher, unique for each machine
* authenticationDatabase - Stores authentication information(continues below)
#### Profile properties

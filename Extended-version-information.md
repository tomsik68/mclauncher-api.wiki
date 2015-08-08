### More information about one version
As this source is the trickiest one, you need to download a JSON file for every minecraft version and keep it. That's because you may need additional libraries for the version and stuff like that.
This is where you find information about our 1.7.3 release:
http://s3.amazonaws.com/Minecraft.Download/versions/1.7.3/1.7.3.json
Again, generalized: `http://s3.amazonaws.com/Minecraft.Download/versions/<VERSION>/<VERSION>.json`

----

#### More JSON
This are the contents of version information JSON file:
```
{
  id: "1.7.3",
  time: "2013-12-06T14:55:34+01:00",
  releaseTime: "2013-12-06T14:55:34+01:00",
  type: "release",
  minecraftArguments: "--username ${auth_player_name} --version ${version_name} --gameDir ${game_directory} --assetsDir ${assets_root} --assetIndex ${assets_index_name} --uuid ${auth_uuid} --accessToken ${auth_access_token} --userProperties ${user_properties}",
  minimumLauncherVersion: 12,
  assets: "1.7.3",
  libraries: [
    {
      name: "java3d:vecmath:1.3.1"
    },
    {
      name: "net.sf.trove4j:trove4j:3.0.3"
    },
    {
      name: "com.ibm.icu:icu4j-core-mojang:51.2"
    },
    {
      name: "net.sf.jopt-simple:jopt-simple:4.5"
    },
    {
      name: "com.paulscode:codecjorbis:20101023"
    },
    {
      name: "com.paulscode:codecwav:20101023"
    },
    {
      name: "com.paulscode:libraryjavasound:20101123"
    },
    {
      name: "com.paulscode:librarylwjglopenal:20100824"
    },
    {
      name: "com.paulscode:soundsystem:20120107"
    },
    {
      name: "io.netty:netty-all:4.0.10.Final"
    },
    {
      name: "com.google.guava:guava:15.0"
    },
    {
      name: "org.apache.commons:commons-lang3:3.1"
    },
    {
      name: "commons-io:commons-io:2.4"
    },
    {
      name: "net.java.jinput:jinput:2.0.5"
    },
    {
      name: "net.java.jutils:jutils:1.0.0"
    },
    {
      name: "com.google.code.gson:gson:2.2.4"
    },
    {
      name: "com.mojang:authlib:1.2"
    },
    {
      name: "org.apache.logging.log4j:log4j-api:2.0-beta9"
    },
    {
      name: "org.apache.logging.log4j:log4j-core:2.0-beta9"
    },
    {
      name: "org.lwjgl.lwjgl:lwjgl:2.9.1-nightly-20131120"
    },
    {
      name: "org.lwjgl.lwjgl:lwjgl_util:2.9.1-nightly-20131120"
    },
    {
      name: "org.lwjgl.lwjgl:lwjgl-platform:2.9.1-nightly-20131120",
      natives: {
        linux: "natives-linux",
        windows: "natives-windows",
        osx: "natives-osx"
      },
      extract: {
        exclude: [
          "META-INF/"
        ]
      }
    },
    {
      name: "net.java.jinput:jinput-platform:2.0.5",
      natives: {
        linux: "natives-linux",
        windows: "natives-windows",
        osx: "natives-osx"
      },
      extract: {
        exclude: [
          "META-INF/"
        ]
      }
    },
    {
      name: "tv.twitch:twitch:5.12"
    },
    {
      name: "tv.twitch:twitch-platform:5.12",
      natives: {
        linux: "natives-linux",
        windows: "natives-windows-${arch}",
        osx: "natives-osx"
      },
      extract: {
        exclude: [
          "META-INF/"
        ]
      },
      rules: [
        {
          action: "allow"
        },
        {
          action: "disallow",
          os: {
            name: "linux"
          }
        }
      ]
    },
    {
      name: "tv.twitch:twitch-external-platform:4.5",
      natives: {
        windows: "natives-windows-${arch}"
      },
      extract: {
        exclude: [
          "META-INF/"
        ]
      },
      rules: [
        {
          action: "allow",
          os: {
            name: "windows"
          }
        }
      ]
    }
  ],
  mainClass: "net.minecraft.client.main.Main"
}
```

#### Step-by-step analysis

```
  id: "1.7.3",
  time: "2013-12-06T14:55:34+01:00",
  releaseTime: "2013-12-06T14:55:34+01:00",
  type: "release",
```

We already know these from the version list description page, right?


----


```
  minecraftArguments: "--username ${auth_player_name} --version ${version_name} --gameDir ${game_directory} --assetsDir ${assets_root} --assetIndex ${assets_index_name} --uuid ${auth_uuid} --accessToken ${auth_access_token} --userProperties ${user_properties}",
```
This tells you which arguments need to be passed to minecraft while launching. These arguments are discussed on page [[https://github.com/tomsik68/mclauncher-api/wiki/Minecraft-1.6-Launcher|Minecraft 1.6 Launcher]]

----


```
    "minimumLauncherVersion": 12
```

This tells us which launcher version we need to parse the JSON file properly.

----

```
    "assets": "1.7.3"
```

This is discussed on other page - https://github.com/tomsik68/mclauncher-api/wiki/Minecraft-1.6-resources

----


```
    {
      "name": "net.java.jinput:jinput-platform:2.0.5",
      "natives": {
        "linux": "natives-linux",
        "windows": "natives-windows",
        "osx": "natives-osx"
      },
      "extract": {
        "exclude": [
          "META-INF/"
        ]
      }
    }
```
This is a library entry.
* name = Name of the library. This is more ID than name, because it's later used to create an URL for the library download.
* natives = Name of archives which include natives for different OSs.
* extract = Rules for extracting the library.


----


```
    "mainClass": "net.minecraft.client.main.Main",
```

This is the class in minecraft.jar that contains main method.


----

```
  "rules": [
    {
      "action": "allow"
    },
    {
      "action": "disallow",
      "os": {
        "name": "osx",
        "version": "^10\\.5\\.\\d$"
      }
    }
  ],
  "incompatibilityReason": "There is a bug in LWJGL which makes it incompatible with OSX 10.5.8. Please go to New Profile and use 1.5.2 for now. Sorry!"
```

These rules probably tell the launcher which OSs have problems with the minecraft version. //TODO needs better description...


### Forge

If you also want to be compatible with Forge versions, you will need to look at this page: [[Version Inheritance & Forge]]
**This page is still WIP, as I didn't figure it out completely. I need to spend more time on this...**

***

### Introduction
Many people come here only to make launcher for their favourite modpack and modpacks without Forge are not modpacks, right? :)

### How forge works
Forge distributes an automated installer which is able to install it as a "version" into official launcher. The installer also installs libraries necessary for the forge version and forge itself. This is important, because we won't need to download them.

### Forge version file
Forge will add a JSON with the same structure as version file.
```
{
  "id": "1.8-Forge11.14.3.1450",
  "assets": "1.8",
  "minecraftArguments": "--username ${auth_player_name} --version ${version_name} --gameDir ${game_directory} --assetsDir ${assets_root} --assetIndex ${assets_index_name} --uuid ${auth_uuid} --accessToken ${auth_access_token} --userProperties ${user_properties} --userType ${user_type} --tweakClass net.minecraftforge.fml.common.launcher.FMLTweaker",
  "time": "2015-06-14T18:04:00+00:00",
  "minimumLauncherVersion": 14,
  "jar": "1.8",
  "mainClass": "net.minecraft.launchwrapper.Launch",
  "releaseTime": "1960-01-01T07:00:00+00:00",
  "type": "release",
  "inheritsFrom": "1.8",
  "libraries": [
    {
      "name": "net.minecraftforge:forge:1.8-11.14.3.1450",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "io.netty:netty-all:4.0.15.Final"
    },
    {
      "name": "net.minecraft:launchwrapper:1.11"
    },
    {
      "name": "org.ow2.asm:asm-all:5.0.3"
    },
    {
      "name": "com.typesafe.akka:akka-actor_2.11:2.3.3",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "com.typesafe:config:1.2.1",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "org.scala-lang:scala-actors-migration_2.11:1.1.0",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "org.scala-lang:scala-compiler:2.11.1",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "org.scala-lang.plugins:scala-continuations-library_2.11:1.0.2",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "org.scala-lang.plugins:scala-continuations-plugin_2.11.1:1.0.2",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "org.scala-lang:scala-library:2.11.1",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "org.scala-lang:scala-parser-combinators_2.11:1.0.1",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "org.scala-lang:scala-reflect:2.11.1",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "org.scala-lang:scala-swing_2.11:1.0.1",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "org.scala-lang:scala-xml_2.11:1.0.2",
      "url": "http://files.minecraftforge.net/maven/"
    },
    {
      "name": "lzma:lzma:0.0.1"
    },
    {
      "name": "net.sf.jopt-simple:jopt-simple:4.5"
    }
  ]
}
```

I doubt you didn't spot the difference, so I will highlight some of the differences and properly explain them:
+ `"jar": "1.8"` 
+ `"inheritsFrom": "1.8"`

#### jar
The JAR field allows version to select which JAR it will use. For example, `1.8` means, that instead of loading JAR in `.minecraft/versions/1.8-Forge11.14.3.1450/1.8-Forge11.14.3.1450.jar`, it will load `.minecraft/versions/1.8/1.8.jar`.

#### inheritsFrom
This field tells you to basically copy all unset things plus libraries from version it specifies.
That means, if Forge-1.8 "inherits from" 1.8, we will append all libraries from 1.8 to Forge-1.8, all compatibility rules from 1.8. Other non-array fields in Forge-1.8 will be overwritten in case they're not present in Forge-1.8.json. 

If you want to see implementation of what I just described above, you can take a look at my implementation of doInherit in MCDownloadVersion: https://github.com/tomsik68/mclauncher-api/blob/master/src/main/java/sk/tomsik68/mclauncher/impl/versions/mcdownload/MCDownloadVersion.java#L168
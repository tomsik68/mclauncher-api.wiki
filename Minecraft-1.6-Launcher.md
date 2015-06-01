### Introduction
Minecraft 1.6 Launcher doesn't have to do as much as the older launcher, but it has more options, which is why it took me so long to reverse-engineer it.
### Launching process outline
This section briefly describes what to do:

1. Check what libraries you need(you should have them downloaded by now).
2. You need version you want to play.
3. You must be logged in and have session token + UUID.
4. Before every launch, you must not forget to extract natives somewhere. The directory where you extracted them is called [PATH_TO_NATIVES]
5. Build the command as described on this page and run it. This will launch the game.

### Let's build the command line...
Minecraft can now be launched without java programming knowledge. This means you can create launcher in any programming language you wish! The only thing you need to do is to build extremely long command and run it :), so let's get into it.

I've managed to capture the starting minecraft command(again, sensitive values are replaced). This command was actually tested on my Linux system, so if you manually extract natives to `/home/username/.minecraft/versions/1.7.4/1.7.4-natives-465710590807496` you can run minecraft with this:
```
/usr/lib/jvm/java-6-openjdk-amd64/jre/bin/java 
-Xmx1G 
-Djava.library.path=/home/username/.minecraft/versions/1.7.4/1.7.4-natives-465710590807496
-cp 
/home/username/.minecraft/libraries/java3d/vecmath/1.3.1/vecmath-1.3.1.jar:/home/username/.minecraft/libraries/net/sf/trove4j/trove4j/3.0.3/trove4j-3.0.3.jar:/home/username/.minecraft/libraries/com/ibm/icu/icu4j-core-mojang/51.2/icu4j-core-mojang-51.2.jar:/home/username/.minecraft/libraries/net/sf/jopt-simple/jopt-simple/4.5/jopt-simple-4.5.jar:/home/username/.minecraft/libraries/com/paulscode/codecjorbis/20101023/codecjorbis-20101023.jar:/home/username/.minecraft/libraries/com/paulscode/codecwav/20101023/codecwav-20101023.jar:/home/username/.minecraft/libraries/com/paulscode/libraryjavasound/20101123/libraryjavasound-20101123.jar:/home/username/.minecraft/libraries/com/paulscode/librarylwjglopenal/20100824/librarylwjglopenal-20100824.jar:/home/username/.minecraft/libraries/com/paulscode/soundsystem/20120107/soundsystem-20120107.jar:/home/username/.minecraft/libraries/io/netty/netty-all/4.0.10.Final/netty-all-4.0.10.Final.jar:/home/username/.minecraft/libraries/com/google/guava/guava/15.0/guava-15.0.jar:/home/username/.minecraft/libraries/org/apache/commons/commons-lang3/3.1/commons-lang3-3.1.jar:/home/username/.minecraft/libraries/commons-io/commons-io/2.4/commons-io-2.4.jar:/home/username/.minecraft/libraries/net/java/jinput/jinput/2.0.5/jinput-2.0.5.jar:/home/username/.minecraft/libraries/net/java/jutils/jutils/1.0.0/jutils-1.0.0.jar:/home/username/.minecraft/libraries/com/google/code/gson/gson/2.2.4/gson-2.2.4.jar:/home/username/.minecraft/libraries/com/mojang/authlib/1.2/authlib-1.2.jar:/home/username/.minecraft/libraries/org/apache/logging/log4j/log4j-api/2.0-beta9/log4j-api-2.0-beta9.jar:/home/username/.minecraft/libraries/org/apache/logging/log4j/log4j-core/2.0-beta9/log4j-core-2.0-beta9.jar:/home/username/.minecraft/libraries/org/lwjgl/lwjgl/lwjgl/2.9.1-nightly-20131120/lwjgl-2.9.1-nightly-20131120.jar:/home/username/.minecraft/libraries/org/lwjgl/lwjgl/lwjgl_util/2.9.1-nightly-20131120/lwjgl_util-2.9.1-nightly-20131120.jar:/home/username/.minecraft/libraries/tv/twitch/twitch/5.12/twitch-5.12.jar:/home/username/.minecraft/versions/1.7.4/1.7.4.jar
 net.minecraft.client.main.Main
--username USER
--version 1.7.4 
--gameDir /home/username/.minecraft 
--assetsDir /home/username/.minecraft/assets 
--assetIndex 1.7.3 
--uuid 123456789123456789123456789 
--accessToken 123456789123456789123456789
--userProperties {"twitch_access_token":["123456789123456789123456789"]} 
--userType mojang
```
### Understanding the command
From what I understood, generalization of the command is as follows:
```
[PATH_TO_JAVA]/java 
[JAVA_PARAMETERS]
Djava.library.path=[PATH_TO_NATIVES]
-cp [PATH_TO_LIBRARY]:[PATH_TO_LIBRARY]:[PATH_TO_LIBRARY]:...
[MINECRAFT_MAIN_CLASS]
--username [USER]
--version [MC_VERSION]
--gameDir [GAME_DIRECTORY]
--assetsDir [ASSETS_DIRECTORY]
--assetsIndex [ASSETS_INDEX_NAME]
--uuid [PLAYER_UUID]
--accessToken [SESSION_ID]
--userProperties [USER_PROPERTIES]
--userType [USER_TYPE]
--server [SERVER_IP]
--port [SERVER_PORT]
```
Note: On windows systems, `[PATH_TO_LIBRARY]` strings are separated by `;` rather than `:`, which is used on *nixes

### Now the options
This table is not final and can change at any time(scroll right to see example values):

|Property name|Command line option|Meaning|Accepted values|Example|
|:-----------:|:----------|:-------------------|:--------------|:------|
|PATH_TO_JAVA|none|Where java is located|File path|/usr/lib/jvm/java-6-openjdk-amd64/jre/bin/java|
|JAVA_PARAMETERS|none|What you want java to do :)|Whatever java wants|-Xmx1G -Xms1G|
|PATH_TO_NATIVES|-Djava.library.path=|Where you extracted your natives(.so, .dll)|File path|/home/username/.minecraft/versions/1.7.4/1.7.4-natives-465710590807496|
|PATH_TO_LIBRARY|check format above|Where a JAR file is located|File path|/home/username/.minecraft/libraries/java3d/vecmath/1.3.1/vecmath-1.3.1.jar|
|MINECRAFT_MAIN_CLASS|none|Class in minecraft.jar which contains main method|Java class name(received while downloading JAR)|net.minecraft.Minecraft|
|USER|--username|Player name|Strings|Tomsik68|
|MC_VERSION|--version|Version of minecraft we're going to play(*TODO:is it used?*)|Strings|1.7.4|
|GAME_DIRECTORY|--gameDir|Where your .minecraft folder is|File path|/home/username/.minecraft|
|ASSETS_DIRECTORY|--assetsDir|Where your assets folder is|File path|/home/username/.minecraft/assets|
|ASSETS_INDEX_NAME|--assetsIndex|Which assets index to use(documentation in progress)|Strings|1.7.3, legacy,...|
|PLAYER_UUID|--uuid|Player's UUID|Strings|5df1asd65f1asd65fas1|
|SESSION_ID|--accessToken|Session ID(part of authentication)|Strings|as4df6845asdf6as|
|USER_PROPERTIES|--userProperties|User properties received via Yggdrassil auth|JSON object|`{"twitch_access_token":["123456789abcdefghijklmnopqrstuvwxyz123456789"]}`
|USER_TYPE|--userType|Type of user account|mojang/legacy|mojang|
|SERVER_IP|--server|IP Adress of server to connect to (Optional)|IP adresses|127.0.0.1|
|SERVER_PORT|--port|Port of server to connect to(only if server is specified)|Port numbers|25565|

### What to do next
Just run the command. Be it in java using `ProcessBuilder`, in python using `subprocess` or in Visual Basic using `Shell`, it'll always work.
This is really where Launcher's work ends. Minecraft should be running after this step. Tip: If you want a little neat console window, all you need to do is to read from the process's stdout stream. However, you need to lookup your language tutorial to do this, as I only know how to do that in java(`Process.getInputStream()` may be used, along with a `BufferedReader` to read input line by line like I do that in TestMCDownloadLaunch for example) :)

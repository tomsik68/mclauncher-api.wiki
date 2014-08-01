### Introduction
This page will describe what to do to get minecraft running WITHOUT a launcher. So, unless you're a real nerd/geek kind of person, you will probably get a headache or a clue about how minecraft launching system works :)

### How's this page important?
To get minecraft working on systems, where it shouldn't work always requires some hacking. Closed launchers prevent this hacking, so sometimes it's better to do things by hand.

### Start Game!
This mysterious button shines everytime you open launcher. So what's behind it?
For better readability, this page is just to give you order of operations described on other pages. Enjoy reading! :)

#### Login Process
Login is the very first thing to do while launching minecraft. To login successfully, you obviously need player's login credentials. [Read more about this...](https://github.com/tomsik68/mclauncher-api/wiki/New-Minecraft-authentication-a.k.a.-Yggdrasil)

#### Download minecraft.jar
Minecraft.jar is the file you need to run the game itself. There are more sources of these files. Each source offers different versions. I suggest you use the newest one (`s3.amazonaws.com/Minecraft.Download/`) [Read more about this...](https://github.com/tomsik68/mclauncher-api/wiki/Where-to-download-minecraft.jar)

### Download resources
Minecraft.jar is however not the only thing you need to play the game. You also need to download resources like sounds, art, translations, fonts etc. 
More about resources can be found on pages about sources of Minecraft.jar

### Download libraries
For the newest version, this is the most painful thing you can ever imagine. Libraries are mentioned on the pages about downloading Minecraft.jar file too. 

### Which version did you download?
If you downloaded a JAR file from assets.minecraft.net, you now need to write a simple applet stub in java(something like the old launcher). 
// TODO finish this page :)
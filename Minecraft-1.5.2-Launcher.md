### What's this page about?
This page will be about launching minecraft 1.5.2 or older versions. Versions `>=1.5.2` work very differently from versions 1.6+. These require you to write launcher or loader thing in java, because minecraft in these versions is provided as subclass of applet. 

These versions require you to create the JFrame with an AppletStub inside it and then run minecraft. This page describes what's happening inside the [Relauncher](https://github.com/tomsik68/mclauncher-api/blob/master/src/main/java/sk/tomsik68/mclauncher/impl/versions/mcassets/Relauncher.java) class, so you can open it  if you want. **Yes, you need to know java to understand this.**
### The process
1. Load all libraries neccessary
2. Create an AppletStub subclass
3. Set AppletStub parameters
4. Add the AppletStub to a JFrame
5. Run the AppletStub

### Load all libraries
MineCraft doesn't run on pure java, so you need to load a few libraries before starting it. Loading libraries is done by using [CustomClassLoader](https://github.com/tomsik68/mclauncher-api/blob/master/src/main/java/sk/tomsik68/mclauncher/impl/versions/mcassets/CustomClassLoader.java). This ClassLoader basically allows you to add your own `java.io.File`s to classpath. So you can use it to add LWJGL JARs.

These JARs are required:
* jinput.jar
* lwjgl.jar
* lwjgl_util.jar
Please note that this is also recommended order for loading them. It's not too important, but I didn't test other orders of loading them. 

After you load all these JARs, you have to specify where native files are. Native files are .SO, .DLL or .DYLIB. You must downloaded them along with minecraft libraries :). There are 2 System properties that need to be set if you want natives to work properly. The properties are: `org.lwjgl.librarypath` and `net.java.games.input.librarypath` and they're expected to be set to an absolute path of natives folder, which contains all native files. Something like this:
`
System.setProperty("org.lwjgl.librarypath", new File(gameDir,"bin"+File.separator+"natives").getAbsolutePath());`
`System.setProperty("net.java.games.input.librarypath", new File(gameDir,"bin"+File.separator+"natives").getAbsolutePath());`
### Create AppletStub subclass
Basically, you need to come up with something like [LauncherComponent](https://github.com/tomsik68/mclauncher-api/blob/master/src/main/java/sk/tomsik68/mclauncher/impl/versions/mcassets/LauncherComponent.java). Because my LauncherComponent is so messy, I'm going to note some important parts of it on this wiki page. First of all, it's really important that you register your AppletStub subclass as a system property, or it may not work with forge etc. This is accomplished by: 

`System.setProperty("minecraft.applet.WrapperClass", getClass().getName());` (LauncherComponent.java,line #27)

Once you call start method of Applet, the AppletStub should create a minecraft Applet and start it. Periodic calls to repaint() method are recommended, or else the applet won't draw nicely :).

Another important part of your AppletStub is the replace() method. It has to do exactly what that one in my LauncherComponent does. Don't ask me why, it's just regular java applet initialization code.(LauncherComponent.java,line #97)

### Applet parameters
Your custom AppletStub should also contain a Map of Applet parameters(LauncherComponent.java,line #23)
Here's a table of all parameters and their values accepted by minecraft applet:

| Parameter Name | Description    |Acceptable Values|Required |
| :------------- | :--------------|:--------------: |:----: |
| username | Player name, player should be logged in(can be changed as you wish)|all strings < 32 chars|x|
| sessionid | Session ID - sort of password, but not password | random strings | x |
| downloadticket | This isn't used anymore, always has value 'deprecated' | `deprecated` | x |
| latestversion | Old way to tell launcher, that there's an update available(actually downloaded from the internet while logging in legacy way) | unix timestamps | x |
| stand-alone | Whether to display the 'Quit' button in main menu | `true` or `false` |  |
| demo | If this is a demo. | `true` or `false` | |
| server | Server IP to play on. If this is specified, mc will connect to the server | IPv4 addresses, 127.0.0.1 etc | |
| port | Port of server to play on. | port number | Only if `server` is set |
| fullscreen | Whether to start fullscreen (not sure if this works) | `true` or `false` |  |

### Add Applet to JFrame and start it
I'm not going to brag about Java Swing library in this section... 
 **I'd like to point out, that before starting, you need to resize your AppletStub to match the JFrame**
After you resized it correctly, nothing should be in your way to start minecraft!
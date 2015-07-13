### Summary
This page describes how to actually run game after you've got everything set up.

### More versions, one way
There are more types of MC versions, but just one way of running them! That's what makes MCLauncherAPI useful. The MCDownload source contains most of MC versions, but some of them(11w47a e.g.) are still stuck on assets.minecraft.net source. 

So, in order to run minecraft, you firstly need to generate a command, which you will run later. The great thing about this is, that the command can be modified before it will be run by the system.
    IVersion version;
    ISession session;
    IMinecraftInstance mc;
    IServer server;
    ILaunchSettings settings;
    IModdingProfile mods;

    List<String> command = version.getLauncher().getLaunchCommand(
        /* login session */
        session,
        /* minecraft instance where to run the game */
        mc,
        /* server to connect to after launching */
        server, 
        /* the version of minecraft we want to run */
        version,
        /* launch settings */
        settings,
        /* mods to be injected */
        mods
    );

This will create the ultimate long command to run Minecraft. After you created this command, you need to create a process based on it, which will be the actual game! We're really close! Don't stop! :)

    List<String> command = ...;
    ProcessBuilder pb = new ProcessBuilder(command);
    Process game = pb.start();

Now variable `game` stores the process which is running Minecraft! You can kill it, wait for it to close etc or do whatever you want with it.

If you're unsure about what I wrote about on this page, I recommend you check out the actual code right here: https://github.com/tomsik68/mclauncher-api/blob/master/src/test/java/TestMCDownloadLaunch.java
It really helps to learn by example...
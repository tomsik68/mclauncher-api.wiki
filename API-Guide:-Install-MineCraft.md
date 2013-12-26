### Installing
By installing Minecraft, I mean downloading all related files, like resources, libraries and the game jar file. All these features I named are included in MCLauncher-API, so you don't even have to care about everything what is behind launching Minecraft.

All you need to do is this:
```
IMinecraftInstance mc; // you need to pass in minecraft instance to install to
IVersion version; // supply version to launch
IProgressMonitor progressMonitor; // if you want to see what's happening, implement a progress monitor

version.getInstaller().install(version, mc, progressMonitor);

```
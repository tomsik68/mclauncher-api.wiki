### Introduction

Minecraft is based on LWJGL and that means it's needed for Minecraft to work. However, there's more than just LWJGL. There are more libraries Minecraft is based upon(fancy math stuff, network I/O etc.) these libraries make Minecraft better and Minecraft couldn't work without them. On this page, I'll show you how to download and install them properly.

### Getting started

In the first part of the page, we'll only need this library entry:
```

    {
      "name": "net.java.jinput:jinput:2.0.5"
    }

```

*Library path* is really useful String which is used both in downloading and searching for the file, so we're going to create the library path at first. 

Library path from: `net.java.jinput:jinput:2.0.5` would be `net/java/jinput/jinput/2.0.5/jinput-2.0.5.jar`. If you understand how this is created, you don't need to read whole paragraph, as it's about the library path creation...

Consider this name: `net.java.jinput:jinput:2.0.5`. To create a path from the name, we need to split it up to 3 parts: package, name and version(they're divided by `:`). So package for this one is `net.java.jinput`, name is `jinput` and version `2.0.5`. Now to create a path, we take package at first and replace all dots with `/`. So our libraryPath is `net/java/jinput`. Now we append one `/` to the end and we can continue with adding name and another `/` at the end: `net/java/jinput/jinput/`. Now add version to the end: `net/java/jinput/jinput/2.0.5`. Now, build another string, say jarName by adding name and version together split up by `-` and adding the JAR extension to the end. JarName is `jinput-2.0.5.jar` (the second `-` was added). Now, as you may have guessed, add jarName to the end of libraryPath. And you're done! The result is `net/java/jinput/jinput/2.0.5/jinput-2.0.5.jar`.

### Using LibraryPath in URL
Base URL for libraries is `https://libraries.minecraft.net/`. When you append your libraryPath to this, you will get a nice file download of the JAR! 

Now where do you save JAR? Well, nicely enough, libraries are saved in `.minecraft/libraries/<libraryPath>`.

**Don't forget to replace `/` by file path separator of your OS (`\` on windows, `/` on Linux, `/` on Mac)**

### Natives
Natives are OS-specific files which need to be downloaded along with libraries. Mojang made it really easy, so let's take a quick look at how to download them:

LibraryPath in this case changes, so that library name also contains `-<PLATFORM>`. So if we take a library like jinput-platform:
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

Its library would be `net/java/jinput/jinput-platform/2.0.5/jinput-platform-2.0.5.jar`. However, as it contains the "natives" section, libraryPath will be modified. To modify it, you need to look up your OS in "natives" section to get the string. For example, I'm on linux, so my PLATFORM_STRING would be "natives-linux" *it's NOT generalizable, you must load it from JSON, because official launcher does that.*

Instead of `jinput-platform-2.0.5.jar`, there'll be `jinput-platform-2.0.5-<PLATFORM_STRING>`. So the full library path will be: `net/java/jinput/jinput-platform/2.0.5/jinput-platform-2.0.5-<PLATFORM_STRING>.jar`. 

Windows users use `net/java/jinput/jinput-platform/2.0.5/jinput-platform-2.0.5-natives-windows.jar`,   
 linux users use  `net/java/jinput/jinput-platform/2.0.5/jinput-platform-2.0.5-natives-linux.jar`   
and mac users `net/java/jinput/jinput-platform/2.0.5/jinput-platform-2.0.5-natives-osx.jar`.
__Please note, that PLATFORM_STRINGs sometimes contain a required parameter `${arch}`. You need to change that to either `32` or `64` depending on your system's architecture.__

Minecraft launcher also does the job of extracting natives somewhere, but I need to do more research, as even I don't know how to do that. So please sit back, code your launchers and I'll find this out for you :)
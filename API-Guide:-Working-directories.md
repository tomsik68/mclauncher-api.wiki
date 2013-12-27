### Summary
This page is going to teach you where to find minecraft-related files. Please note you can always change the directory structure, but this page will show you how minecraft launcher does it.

### Know your operating system
If you wanted to create all from scratch, you'd need to look at page which describes where to find working directories on different OSs and how minecraft recognizes them. **However, you don't need to**. MCLauncher-API handles that for you. All you need to do, is this:
```
    File workingDirectory = Platform.getCurrentPlatform().getWorkingDirectory();
```
Really, that's all. There's nothing more about it. The method getCurrentPlatform() returns operating system the  launcher is currently running on and getWorkingDirectory() returns the default working directory on that operating system.
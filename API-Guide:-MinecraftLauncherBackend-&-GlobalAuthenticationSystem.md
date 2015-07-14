## Introduction
MCLauncherAPI 0.3 introduced a new way of interacting with the API which doesn't involve knowing about how login systems work, which version lists need to be picked etc. It's really much simplier than messing around with VersionLauncher, LoginSystem, ProfileIO or other internal objects. MinecraftLauncherBackend is very straightforward system.

### GlobalAuthenticationSystem

Do you switch launchers as often as me? Then you should know that it gets annoying to enter password everytime you switch launchers. GlobalAuthenticationSystem aims to eliminate this issue and add more security to MCLauncherAPI. GlobalAuthenticationSystem allows you to use existing profile in .minecraft folder(if there is one) without prompting users for password.

Obtaining an ISession object now gets really easy:
```
String[] authProfileNames = GlobalAuthenticationSystem.getProfileNames();
// TODO: give user opportunity to select a profile
int selection;

ISession loginSession = GlobalAuthenticationSystem.login(authProfileNames[selection]);
```
**Note: If user has no profiles, you need to ask for password and log in legacy style as described here: [[API Guide: Login]]**

**Note 2: You can also use `GlobalAuthenticationSystem.login(null);`, but only in case user has exactly 1 profile. If they have more, exception will be thrown.**

### MinecraftLauncherBackend

Here's a quick table of methods that are offered to you:

|Method name|Description|
|:---------:|:----------|
|getLatestVersionInformation|Retrieves information about latest minecraft release and snapshot.|
|getVersionList|Returns list of all available minecraft versions|
|updateMinecraft|Updates specified version of minecraft|
|launchMinecraft|Runs minecraft and returns process|

For more information, check javadocs here: http://tomsik68.github.io/mclauncher-api/javadoc/0.3.1/sk/tomsik68/mclauncher/backend/MinecraftLauncherBackend.html
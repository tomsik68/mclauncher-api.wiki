### Introduction
So you want to write your own launcher, huh? Then you're on the right place. Let me introduce myself first. My name is Tomsik68 and I'll be your guide on this journey.
Before writing a software, you should think about what it should do. Here are some things you might want to include in your launcher:
- Login to minecraft services
- Change minecraft versions
- Automatically extract worlds(ZIPs,RARs)
- Automatically install texture packs & resource packs
- Install mods
- Ping minecraft servers
- Change RAM for minecraft
- Game console for developers
- Run minecraft :)
- Features users request

MCLauncher-API will try to help you with most of these tasks.

**Wise words from wiki author:** 
> This wiki is terribly structured. Use the sidebar to help yourself :)

### Work Ordering
So as we have these features written, we should now tell the order. I chose the easiest order: Do it as we do it while launching minecraft: First, I'll work on login, then remember profile, version list, version install, install libraries, run minecraft, install textures & resources,...

### Where's the project right now?

Here's a little list of what's done([x] = done,[>] = working on it, everything else = not even started):
- [x] Login
- [x] Profile Save/Load
- [x] Download resources
- [x] Download & install libraries
- [x] Launching MC
- [x] RAM changer
- [x] Modding interface
- [>] Ping servers
- [x] Forge compatibility
- [ ] Play offline
- [ ] User-requested features will appear here...

You may have noticed some features had gone away, but that's because this project was at its beginning an attempt to create a launcher. Then, I realized I need more than one launcher, so I changed it to an API and began documenting various aspects of minecraft launcher. It's really fun though :)

#### What can it do right now?

- Login legacy + yggdrassil
- Check version lists
- Download Minecraft along with resources and libraries
- Launch Minecraft
- Use mods that work by being injected to the classpath on versions >=1.6

### Libraries
I can't create the entire launcher on my own, so I'll be using some libraries, which I'll list here:
- JSON-smart 1.1.1 - A small & fast JSON parsing library - http://code.google.com/p/json-smart/
- JOptSimple 4.5 - Command line argument parsing library - http://pholser.github.io/jopt-simple/
- flow-nbt 1.0.0 - reading/writing NBT files - https://github.com/flow/nbt

### WIKI organization
This wiki is split up into 2 parts: Documentation and API Guides.

The documentation part is for those who want to know how the API works or rewrite it to a different language. I basically reverse-engineered the minecraft launcher and wrote that.

API Guides part is for people who are not interested in how the API works, but they want to learn to work with the API. 

A little note: on the right side, you can see a list of pages on the wiki. This list can be used to navigate, but wiki was written in a way so that you shouldn't need it. It's there just in case you're looking for something specific...

### API Guides
**This is for people who want to create their own launcher**

API Guides are located [[here|API-Guide]]
### Documentation 
I'll be documenting these segments of work as I'll work on them, so others will be able to learn from my resources. 

#### Javadocs!
Javadocs are handy. If you want to use them, they're available from maven repository, but also online here(select your version) :
+ 0.3.1: https://tomsik68.github.io/mclauncher-api/javadoc/0.3.1
+ 0.3: https://tomsik68.github.io/mclauncher-api/javadoc/0.3
+ 0.2.1: https://tomsik68.github.io/mclauncher-api/javadoc/0.2.1

#### A word about minecraft versions...

If you're just coding your launcher using this API, you don't need to worry about this, as everything is taken care of for you. However, if you're trying to fork/re-create the API based on wiki, read on. You're probably aware of the fact, that Minecraft launcher was drastically changed with Minecraft release 1.6. This included new login system, new resource download system, more libraries to be downloaded, new way of launching minecraft and more. That's why some sections of this wiki listed in "Documentation" talks about Minecraft versions 1.5.2 or below (&lt;=1.5.2) or Minecraft versions 1.6 or above (>=1.6). Sometimes noted as 1.6+, I'm sorry for inconsistency, I'll clean it up sometime :)


Sections currently documented(the sections are sorted depending on which is happening first in the launcher):
* [[Check status of login servers|Mojang-Services-Status]]
* [[Minecraft legacy login(via login.minecraft.net)|Minecraft-legacy-login]]
* [[New login(Yggdrasil)|New-Minecraft-authentication-a.k.a.-Yggdrasil]]
* [[Old login information saving|Old-login-info-saving]]
* [[New login information saving|New-login-information-saving]]
* [[Working directory location|Working-directory]]
* [[What you need to know before installing minecraft|Before-installing]]
* [[Where to download minecraft.jar|Where-to-download-minecraft.jar]]
* [[Minecraft &lt;= 1.5.2 resources|Old-resources-listing]]
* [[Minecraft >=1.6 resources|Minecraft-1.6-resources]]
* [[How to run Minecraft &lt;=1.5.2 (applet requirements,properties)|Minecraft-1.5.2-Launcher]]
* [[How to run Minecraft >=1.6|Minecraft-1.6-Launcher]]

### Utilities
* JSON viewer(formats JSON string) - http://jsonviewer.stack.hu/
* Bytecode-viewer(decompiles a JAR using 3 decompilers) - https://github.com/Konloch/bytecode-viewer

### Are you smarter?
If you know more, you can feel free to fork the repo, add your own knowledges to wiki or improve on the code. After that, you can even pull-request the changes and I'll most likely accept them :)

### Are you less smart?
Feel free to open an issue to ask RELATED questions. Before asking a question, please spend some time searching the whole issue list - https://github.com/tomsik68/mclauncher-api/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+is%3Aopen

### Let's chat!
There's an official gitter channel for mclauncher-api. You can stop by whether you need some help with your launcher, want to help others, want to chat about the project in general or just like to stay idle in random chat rooms!


[![Join the chat at https://gitter.im/tomsik68/mclauncher-api](https://badges.gitter.im/tomsik68/mclauncher-api.svg)](https://gitter.im/tomsik68/mclauncher-api?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## Launcher List 
API has been around for short time, but it's already possible to write a working launcher using it! If you're looking for launchers created with this, look at our [[Launcher List Page|Launcher-List]]

If you want your launcher to be listed, toss me an e-mail to tomsik68@gmail.com or edit the wiki page yourself :)
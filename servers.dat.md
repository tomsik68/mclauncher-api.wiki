### Introduction
You probably know, that you can save your favourite servers in the multiplayer menu in minecraft. But where are these servers saved?  `.minecraft/servers.dat`. You may ask, why would a launcher want to access this in the first place? To show information about favourite servers. I mean, if our user wants to play on a specific server and the server is down, is there a point in downloading updates and waiting for the game to start? And also, just to extend functionality of mclauncher-api :)

### servers.dat structure
As I mentioned, servers are saved in `.minecraft/servers.dat`. This file is an uncompressed NBT file. If you don't know what NBT is, I recommend you to read about it here: https://raw.githubusercontent.com/FliPPeh/cNBT/master/NBT.txt . 

In the root tag, servers.dat contains single `TAG_LIST` named servers of `TAG_COMPOUND`s. Each TAG_COMPOUND holds information about exactly one server. Each such compound MUST have a `TAG_STRING` called `ip` where IPv4 address or hostname and port number are stored. You don't have to store port number with IP address if it is `25565`(the default minecraft port). If it's different, however, you need to prefix it with a `:` and append it after IP address. For example, if your port number is 12345: `127.0.0.1:12345` or `play.itsjerryandharry.com:12345` . 

If you want to see this structure for yourself, you can download a tool such as [NBTExplorer](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-tools/1262665-nbtexplorer-nbt-editor-for-windows-and-mac) to view your `servers.dat` file.

_Quick note: mclauncher-api is not an NBT library, so it uses [flow-nbt](https://github.com/flow/nbt) to read NBT files._
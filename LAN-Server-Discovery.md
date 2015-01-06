### Introduction
Minecraft allows you to play multiplayer on LAN easily using the Open to LAN option. But how does this work? How does Minecraft find a server on LAN?

### Network setup
The answer is, that server with Open to LAN option announces iself like every minute or so. On a UDP socket.
To receive a message from server, you need to open a multicast socket on port 4445 and add it to socket group "224.0.2.60". (This can be seen in https://github.com/tomsik68/mclauncher-api/blob/master/src/main/java/sk/tomsik68/mclauncher/impl/servers/VanillaServerFinder.java#L22 lines 22 up to 27).

After you open a socket, you need to wait for messages in the socket.

### Message format
All you get in the UDP packet is a string, which looks like this:
`[AD]54345[/AD][MOTD]Tomsik68's world[/MOTD]`
The string enclosed between `[AD]` and `[/AD]` is actually number of port where the server is running and `[MOTD][/MOTD]` surrounds text which is displayed by Minecraft client.
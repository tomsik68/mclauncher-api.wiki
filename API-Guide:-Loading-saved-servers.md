### Introduction
Are you developing launcher for a server? Do you want your users to be able to jump straight onto their favourite servers after the launching process is finished? Then look no further!

Related file: TestVanillaServerStorage.java

### Loading servers

First, you need to have your minecraft instance available. In minecraft instance, you can quickly get to server storage. Server storage, similarly to profile storage, allows 2 operations: read all servers, re-write all servers.

To load all servers from minecraft instance:

    IMinecraftInstance mc;
    ServerInfo[] servers = mc.getServerStorage().loadServers();

That's it! Now, you have all saved servers in an array. ServerInfo is an object that has name, IP, port and icon.  IP is either a hostname or an IPv4 address string(`127.0.0.1`). Unlike in servers.dat, port is ALWAYS set to something. Even if it's not in the file, mclauncher-api knows it's `25565`, so you don't need to worry about it. Name is a human-readable description of the server set by the user who saved the server. Icon is saved as a base64-encoded string, so you need to figure out how to get image out of it yourself if you need that ;)

### Adding a server

To add a server to storage, load all servers, add your new server to array and then save the new array back:

    IMinecraftInstance mc;
    ServerInfo myServer = ...; // create your ServerInfo object
    ServerInfo[] servers = mc.getServerStorage().loadServers();
    // BEGIN: array append
    ServerInfo[] newServers = new ServerInfo[servers.length + 1];
    System.arrayCopy(servers, 0, newServers, 0, servers.length);
    newServers[servers.length] = myServer;
    // END: array append
    mc.getServerStorage().saveServers(newServers);

__If you do `mc.getServerStorage().saveServers(new ServerInfo[]{myServer});`, you will wipe all other servers from the cache! Don't do that or users will blame you!__
=== Introduction ===
As you were able to see, the new launcher has ability to tell you if mojang login services are online. I'll document this feature right here.
==== Request service status ====
The only thing you need to do is send a HTTPGet request to http://status.mojang.com/check.
==== Response ====
In a response, you get a short JSON array:
{{{
[
    {"minecraft.net":"green"},
    {"login.minecraft.net":"green"},
    {"session.minecraft.net":"green"},
    {"account.mojang.com":"green"},
    {"auth.mojang.com":"green"},
    {"skins.minecraft.net":"green"}
]
}}}
This array describes status of all services mojang runs.
* minecraft.net = website
* login.minecraft.net = old login service
* session.minecraft.net = multiplayer authentication
* account.mojang.com = mojang account system
* auth.mojang.com = Yggdrassil login service
* skins.minecraft.net = Skins service(not sure how this service works though)
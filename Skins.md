### Introduction
This page will describe how to download player's skin. This however only applies for player names, which will later be changed to UUIDs, so this guide will probably be outdated very fast.

### How skins are saved
Skin is just a single `.png` file saved on mojang's server. If you're looking for layout, it's pixel-aligned, which means that all skins have the same resolution. To get more information about how the file is organized, there's [an article on mc wiki](http://minecraft.gamepedia.com/Skin#Creating_a_skin) about it.

### Where skins are saved
This is the key part of this page. Retrieving a player skin is nothing else than downloading a single file. To build the URL, you only need player's name: `https://s3.amazonaws.com/MinecraftSkins/<PLAYER_NAME>.png`. Just substitute `<PLAYER_NAME>` and you're good to go. Here, download my skin :) [https://s3.amazonaws.com/MinecraftSkins/Tomsik68.png](https://s3.amazonaws.com/MinecraftSkins/Tomsik68.png)

There's also another URL for this, which is newer: `https://skins.minecraft.net/MinecraftSkins/<PLAYER_NAME>.png`

Please note, that player names are **CaSe-SeNsItIvE**!
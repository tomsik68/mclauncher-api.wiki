### Introduction
Minecraft 1.6 introduced a new resource system. This resource system migrates some file downloads and also some paths in minecraft directory.

### Index & Object
The new resource system is made of indexes and objects. Index tells you which objects exist and object is a file. 

### Where are indexes
Index can only be downloaded after you download a MC version description file(the JSON thingy). The JSON thingy includes `assets` key, which tells you which index you need to check. If there's no `assets`, launcher defaults to `legacy`. Once you're ready to download index, you can download it from `https://s3.amazonaws.com/Minecraft.Download/indexes/<INDEX_NAME>.json`. where INDEX_NAME is name of index. You should have this from your JSON file. Indexes are downloaded to `.minecraft/assets/indexes/<INDEX_NAME>.json` . Once you download it, you need to parse it of course.

#### Parsing index
Parsing index is quite easy. All it contains is bunch of objects(I'm not pasting all of them, since that would take too much space.):
```
{
  objects: {
    icons/icon_16x16.png: {
      hash: "bdf48ef6b5d0d23bbb02e17d04865216179f510a",
      size: 3665
    },
    icons/icon_32x32.png: {
      hash: "92750c5f93c312ba9ab413d546f32190c56d6f1f",
      size: 5362
    },
    icons/minecraft.icns: {
      hash: "991b421dfd401f115241601b2b373140a8d78572",
      size: 114786
    },
    lang/af_ZA.lang: {
      hash: "a9ea89177fbf3f10e527102451eb1469671530d4",
      size: 69996
    }
}    
```
`objects` is list of all files you need to download. Each file has hash and size. Now you need to download these files. Say we want to download 'icons/icon_32x32.png'. The URL would look like this: 
`http://resources.download.minecraft.net/92/92750c5f93c312ba9ab413d546f32190c56d6f1f`. 
Generalized, you build the URL by starting it with `http://resources.download.minecraft.net/` then, you append first 2 characters from hash and then the whole hash: `http://resources.download.minecraft.net/<HASH_FIRST2>/<HASH>` . So this is the URL you need to download. The URL is only downloaded if there's no local file or local file has different size than the online one.

Objects are then downloaded to `.minecraft/assets/objects/<HASH_FIRST2>/<HASH>`. So our icons/icon_32x32.png would be downloaded to `.minecraft/assets/objects/92/92750c5f93c312ba9ab413d546f32190c56d6f1f`. The file is just the hash, nothing else. It doesn't use any extension.

### Virtual Indexes
So that was regular index. However, there are also virtual indexes which are handled quite differently. The mostly used virtual index is legacy. Base directory for virtual assets is `.minecraft/assets/virtual/<INDEX_NAME>/`.
If you get an object like this one:
```
icons/icon_16x16.png: {
      hash: "bdf48ef6b5d0d23bbb02e17d04865216179f510a",
      size: 3665
    }
```
It should be downloaded to `.minecraft/assets/virtual/<INDEX_NAME>/icons/icon_16x16.png`. The download URL is the same as previous.
### Summary
Profile I/O is essential for those who want to read profile information from official launchers. Of course, you can invent better ways to store account credentials, but these are the official ones.

### Two login systems
I'm constantly bragging about two different login systems. And this page is not an exception. There really are 2 login systems and in the current version of API, you need to decide which one you should take yourself.

I recommend you do it this way: Search for file from old launcher. If it's there, use it to login, save the password using the new system and remove the old file(since it's really easy to get the password from it).

### Loading
If someone installs your launcher, I assume they've got their vanilla minecraft launcher file there, so you can load it with just this code:

        // you may have one static LegacyProfileIO instance...
        IMinecraftInstance mc; // you need to provide minecraft instance...
        IProfileIO io = new LegacyProfileIO(new File(mc.getDirectory(), "lastlogin"));
        IProfile[] profiles = null;
        try {
            profiles = io.read();
        } catch (Exception e) {
            e.printStackTrace();
        }

That's it! You can now continue working with array `profiles`. It's worth to mention, that profiles array returned from LegacyProfileIO always contains one elements. That's because this old login file format can only save one user profile. However, ProfileIO can return any amount of profiles, so you better work with `n` profiles instead of one profile, because the new file can remember more of them...

---

Loading with YggDrassil is similar:

    IMinecraftInstance mc;  // you need to provide minecraft instance...
    YDProfileIO io = new YDProfileIO(new File(mc.getDirectory(),"launcher_profiles.json"));
    IProfile[] profiles = null;
    try {
        io.write(new IProfile[] { profile });
        profiles = io.read();
    } catch (Exception e) {
        e.printStackTrace();
    }

YDProfileIO can contain any number of profiles, so you need to handle it proper way(give user a checkbox to choose etc.).

### Saving
It's worth to save users' login details, so they don't have to enter them everytime they want to play. :)

I recommend you use the new Yggdrassil system to save the login details. The legacy way has already been hacked, so I'm considering it deprecated and I'll not document the way to save them that way...
Here it comes, the Yggdrassil way:

    IMinecraftInstance mc;  // you need to provide minecraft instance...
    YDProfileIO io = new YDProfileIO(new File(mc.getDirectory(),"launcher_profiles.json"));
    IProfile[] profiles; // you need to provide an array of profiles 
    try {
        io.write(profiles);
    } catch (Exception e) {
        e.printStackTrace();
    }

It's really simple... **However, you need to have all profiles loaded, since this'll overwrite all the existing profiles saved in the file.**
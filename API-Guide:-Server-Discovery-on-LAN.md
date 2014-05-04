## Introduction

Minecraft's option "Open to LAN" allows players on LAN to see games which are being played, which allows for easy server hosting within LAN. MCLauncher-API now gives you opportunity to list all servers in LAN, which may be useful for launchers. Some players would like to see games being played before they start the difficult process of starting MC. That's why this feature was introduced in our API. 

## Step-by-step

The ServerFinder API is based on observers as well, which allows for better integration with many services. First thing you need to do is to create your ServerFinder. Currently, there's only VanillaServerFinder which uses vanilla MC's protocol to find servers in LAN.
```
VanillaServerFinder finder = new VanillaServerFinder();
```

Then, register your listener to be notified of new server discoveries. **Please note, that VanillaServerFinder uses another thread, which could cause problems while displaying servers in a GUI, so you need to take care of that**.
```
finder.addObserver(myObserver);
```

And then, start the magic:
```
finder.startFinding();
```

After that, your observer will get messages when server is found. **WARNING: ServerFinder doesn't remember server(s) it discovered, so you need to take care of that, to filter out servers which you've already listed!!** 

I've done my best to describe the system of ServerFinders, but if you're still confused, take a look at the code example below.


## Code example

This is code from TestServerFinder: 
```
public void test(){
        VanillaServerFinder finder;
        try {
            finder = new VanillaServerFinder();
            finder.addObserver(this);
            finder.startFinding();
            while (finder.isActive()) {
            }
        } catch (UnknownHostException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
}
@Override
    public void onUpdate(IObservable<IFoundServer> observable, IFoundServer changed) {
        System.out.println("Found server: " + changed.getName());
        System.out.println(changed.getIP()+":"+changed.getPort());
    }
```

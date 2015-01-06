This page describes how to include MCLauncherAPI in your projects. MCLauncherAPI targets Java6, but it should work also on higher versions.

**Please note this page still isn't finished, so some things from this tutorial might not work. If you find out something doesn't work, please open a ticket and write a good description of what you were trying to do. I'll be glad to help :) **

### Stable version

If you want to use this in your project, it's recommended to download the latest JAR file available in releases section on top of the page. Except of the API itself, you need [json-smart version 1.1.1](http://code.google.com/p/json-smart/). Add both of these JAR files to build path using your IDE and you're ready to code!

### Development versions

Development versions are usually unstable and lots of these versions can be created in very short time. So only do this if you want to keep up with the latest features even though they're very unstable... 

#### I use Maven

MCLauncherAPI uses maven2 to automate compilation process, so if you know how to use maven, download the project, compile it, publish it to your local repo and add it as a dependency to your project.

#### I don't want to use Maven

You can grab version from the latest commit using `git clone https://github.com/tomsik68/mclauncher-api.git`. Then, add the source to your favourite IDE, then add [json-smart version 1.1.1](http://code.google.com/p/json-smart/) as a library to the project and it should compile!
**Note: This page should be viewed after the tutorial page!**

**_WARNING: If you are running any version at or below 1.18, do NOT join servers unless you know for sure the log4j exploit is patched. You can patch it by redownloading the log4j-core library from Mojang's servers. All log4j versions on Mojang's servers will be patched._**

This tutorial assumes you are using Eclipse. If you aren't, you will have to figure out how to add the files on your own. It also only provides support for decompiling the client and not the server JAR, so you should delete the Server project in Eclipse.

There are two ways you can add libraries, automatic and manual. After you choose a method, read the additional notes below.

## Automatic
Simply run the Fixer: ```java -jar fixer.jar -w PATH_TO_MCP_FOLDER -mode libraries```, where PATH_TO_MCP_FOLDER is your MCP folder location. If you ran decompile.bat, there shouldn't be any errors.

In 1.19 and above, this will also automatically bring native libraries from MCPConfig into your MCP repository. These are ignored by MCP but are still needed to launch.

## Manual

If in 1.19 and above, head to config/joined.fernflower.libs.txt. You must move the libraries that contain the word "native" from MCPConfig into your MCP repository at mcp/jars/libraries. Try to follow the folder formatting used there. You should move the native libraries that correspond to your operating system to save time, but moving all native libraries is okay.

Launch Eclipse. Find your mcp folder and use the eclipse folder inside it as the workspace location.

Then, remove all unresolved libraries, and then add **ALL** libraries that are in jars/libraries. This includes libraries with the word "native" in it (if it is a JAR).

Also add the vanilla JAR in jars/versions.

For **1.18.2 and below**, add the natives folder to the "Native Libraries" section of 1.XX.jar. For example:

![](https://user-images.githubusercontent.com/15678918/60550995-dbccd480-9cf7-11e9-8c2a-0830c14d53bf.PNG)

The folder name should be 1.XX-natives.

## Additional Notes

Remember to select a version of Java in Eclipse that is equal or higher to the version of Java required. You can set this in Eclipse at ```Window -> Preferences -> Java -> Installed JREs```. Also, delete ```-Xincgc``` from your run configurations, as that option is no longer supported.

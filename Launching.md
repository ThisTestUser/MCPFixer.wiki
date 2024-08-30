**Note: This page should be viewed after the tutorial page!**

**_WARNING: If you are running any version at or below 1.18, do NOT join servers unless you know for sure the log4j exploit is patched. ENSURE that the com.mojang.patchy library contains an org folder that leads to JndiLookup.class!_**

In order to launch from the Eclipse IDE, you need to ensure that the libraries are linked to the project in the classpath. The workspace to be selected at the startup screen is at mcp940/eclipse. After launching, you'll see two projects, Client and Server. Delete the Server project as no support is provided for launching that.

There are two ways you can add libraries, automatic and manual. After choosing a method and completing the steps, read the additional notes below.

## Automatic
Simply run the Fixer: ```java -jar fixer.jar -w PATH_TO_MCP_FOLDER -mode libraries```, where PATH_TO_MCP_FOLDER is your MCP folder location. If you ran decompile.bat, there shouldn't be any errors.

## Manual
In Eclipse, remove all unresolved libraries, and then add **ALL** libraries (JAR files) that are in jars/libraries.

Also add the vanilla JAR in jars/versions.

For **1.18.2 and below**, add the natives folder to the "Native Libraries" section of the Minecraft JAR. For example:

![](https://user-images.githubusercontent.com/15678918/60550995-dbccd480-9cf7-11e9-8c2a-0830c14d53bf.PNG)

The folder name should be 1.XX-natives.

## Additional Notes
Remember to select a version of Java in Eclipse that is equal or higher to the version of Java required. You can set this in Eclipse at ```Window -> Preferences -> Java -> Installed JREs```. Also, delete ```-Xincgc``` from your run configurations, as that option is no longer supported.

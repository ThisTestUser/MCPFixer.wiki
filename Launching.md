**Note: This page should be viewed after the tutorial page!**

This tutorial assumes you are using Eclipse. If you aren't, you will have to figure out how to add the files on your own.

Launch Eclipse. Find your mcp folder and use the eclipse folder inside it as the workspace location.

If you only decompiled the client JAR (Warning: No support will be provided for decompiling the server JAR), you can safely delete the Server project.

Then, remove all unresolved libraries, and then add **ALL** libraries that are in jars/libraries. This includes libraries with the word "natives" in it (if it is a JAR).

Also add the vanilla JAR in jars/versions.

Add the natives folder to the "Native Libraries" section of 1.XX.jar. For example:

![](https://user-images.githubusercontent.com/15678918/60550995-dbccd480-9cf7-11e9-8c2a-0830c14d53bf.PNG)

The folder name should be 1.XX-natives.

If you are compiling 1.17 and above, remember to select Java 16, and to delete ```-Xincgc``` from your run configurations, as that option is no longer supported.

You should be ready to go. If you get a glitched icon, head over to jars\assets\indexes and make sure 1.13.json is there. For some reason, I had 1.13.1.json there, which I renamed to 1.13.json to fix the issue.


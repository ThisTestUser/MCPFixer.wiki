**Note: VERSION refers to the version you want to decompile, like 1.13.**

## Starting Up
**This guide is for older Minecraft versions. I last updated this for 1.16.1.**
The first thing you want to do is download mcp940.zip from MCP's servers. This will serve as a starting point for our custom fixes. Extract all files to a folder and open up mcp940/conf/version.cfg. Replace 9.40 with something else (e.g. 9.41) and set the client and server version to the version you want to decompile.

Then, clone MCPConfig (https://github.com/MinecraftForge/MCPConfig/commit/3d06ac3ed73745275458c4087e018937fce525d2) and run "gradlew :VERSION:projectClientApplyPatches" (replace VERSION with your version) using a command prompt or whatever your operating system has. You should actually see the source at versions/VERSION/projects/client/src, but if you want MCP style code, keep going.

If you are unwilling to run this command (as it does take a long time), you may run gradlew :VERSION:makeSRG to get the joined.srg file, and you may look in config.json (same folder as joined.tsrg) for the library versions. Use Forge's maven (https://files.minecraftforge.net/maven) to download the files. For access.txt and exceptions.txt, run gradlew :VERSION:fixAccessLevels and gradlew :VERSION:makeExceptions respectively, although both files are empty as of 1.16.1.

## JARs
First, we got to update some of the JAR files used in the process. You are removing the JARs from mcp940/runtime/bin and adding (and renaming) them from MCPConfig/build/libraries. Note that if you only ran the gradle command for your version, you should see only one version of the JAR there.

* FernFlower - Replace with MCPConfig/build/libraries/net/minecraftforge/forgeflower
* MCInjector - Replace with MCPConfig/build/libraries/de/oceanlabs/mcp/mcinjector
* SpecialSource - Replace with MCPConfig/build/libraries/net/md-5/SpecialSource

The files you moved should have the same names as the files you deleted!

## Configs
Download the correct mappings for your version [here](http://export.mcpbot.bspk.rs/). Extract all the files to your conf folder. fields.csv, methods.csv, and params.csv should be replaced. Note that if the correct mappings don't exist, use the version closest to it (e.g. If 1.15.2 mappings don't exist, use 1.15.1 mappings).

Go to mcp940/conf. Delete patches (the entire folder), exceptor.json, joined.exc, joined.srg, and STATIC_METHODS.txt.

From MCPConfig/build/versions/VERSION/data, add access.txt and exceptions.txt.

From MCPConfig/build/versions/VERSION/data, add joined.srg. Be sure to add back the following to the file:

```
PK: . net/minecraft/src
PK: net net
PK: net/minecraft net/minecraft
PK: net/minecraft/client net/minecraft/client
PK: net/minecraft/client/main net/minecraft/client/main
PK: net/minecraft/realms net/minecraft/realms
PK: net/minecraft/server net/minecraft/server
```

Additionally, if you are doing 1.14+, you should add these too:

```
PK: com com
PK: com/mojang com/mojang
PK: com/mojang/blaze3d com/mojang/blaze3d
PK: com/mojang/blaze3d/platform com/mojang/blaze3d/platform
```
From MCPConfig/versions/VERSION, add constructors.txt.

For the patches, you will need my program to reformat them to the MCP format. Run ```java -jar fixer.jar -i "YOUR_PATH/MCPConfig/versions/VERSION" -o "YOUR_PATH/mcp940/conf"```.

Then, go to mcp.cfg.

Delete the line starting with "UpdateUrl", as MCP won't be receiving updates anymore.

Check for this part:

```
XClientJson     = %(DirConf)s/exceptor.json
XServerJson     = %(DirConf)s/exceptor.json
XClientCfg      = %(DirConf)s/joined.exc
XServerCfg      = %(DirConf)s/joined.exc
```

and replace with this:

```
XClientAccess     = %(DirConf)s/access.txt
XServerAccess     = %(DirConf)s/access.txt
XClientExe      = %(DirConf)s/exceptions.txt
XServerExe      = %(DirConf)s/exceptions.txt
XClientCfg      = %(DirConf)s/constructors.txt
XServerCfg      = %(DirConf)s/constructors.txt
```

Now, find this:

```
CmdExceptor   = %s -jar %s --jarIn {input} --jarOut {output} --mapIn {conf} --log {log} --generateParams --lvt=LVT
CmdExceptorDry = %s -jar %s --jarIn {input} --mapIn {conf} --log {log} --lvt=LVT
```

and replace with:

```
CmdExceptor   = %s -jar %s --in {input} --out {output} --ctr {conf} --acc {acc} --exc {exc} --log {log} --lvt=LVT
CmdExceptorDry = %s -jar %s --in {input} --ctr {conf} --acc {acc} --exc {exc} --log {log} --lvt=LVT
```
For 1.14 and up, search for IgnorePkg, and delete com from the list.

For 1.15.2 and up, add "-isl=0" after "-jvn=1" at the line beginning with "CmdFernflower".

## Commands.py
**It is highly recommended to use Notepad++ to do the following edits.**

Head over to mcp940/runtime, and open up commands.py.

Find the line ```jarslwjgl.append(os.path.join(self.dirjars,self.mcLibraries['lwjgl_util']['filename']))``` and delete it.

Find

```
self.xclientjson = os.path.normpath(config.get('EXCEPTOR', 'XClientJson'))
self.xserverjson = os.path.normpath(config.get('EXCEPTOR', 'XServerJson'))
```

and replace with

```
self.xclientaccess = os.path.normpath(config.get('EXCEPTOR', 'XClientAccess'))
self.xserveraccess = os.path.normpath(config.get('EXCEPTOR', 'XServerAccess'))
self.xclientexe = os.path.normpath(config.get('EXCEPTOR', 'XClientExe'))
self.xserverexe = os.path.normpath(config.get('EXCEPTOR', 'XServerExe'))
```

Find

```
json = {CLIENT: self.xclientjson, SERVER: self.xserverjson}
```

and replace with

```
access = {CLIENT: self.xclientaccess, SERVER: self.xserveraccess}
exe = {CLIENT: self.xclientexe, SERVER: self.xserverexe}
```

Find (warning: actual code is split into two lines)
```
forkcmd = self.cmdexceptor.format(input=excinput[side], output=excoutput[side], conf=excconf[side],
 log=exclog[side], json=json[side])
```

and replace with

```
forkcmd = self.cmdexceptor.format(input=excinput[side], output=excoutput[side], conf=excconf[side], acc=access[side], 
exc=exe[side], log=exclog[side])
```

Find
```
forkcmd = self.cmdexceptordry.format(input=excinputdry[side], conf=excconf[side], log=exclogdry[side], json=json[side])
```

and replace with

```
forkcmd = self.cmdexceptordry.format(input=excinputdry[side], conf=excconf[side], acc=access[side], exc=exe[side], log=exclogdry[side])
```

In total, you should have replaced code 4 times and deleted one line. Keep in mind your indents, as your decompile.bat will fail with a compile error if you don't. To be safe, copy the indent from the previous line and then type the code out.

## Conclusion
At this point, you should run decompile.bat and everything should work properly. If it didn't, that means that you probably messed up somewhere. If you are decompiling a version after 1.16.1, there may need to be future changes that aren't addressed here.

Note: If you encounter errors while recompiling and you do not see any "patch apply failed" errors, do **not** open an issue here. This means that there is an error with the MCP mappings you got from MCPBot, and you most likely are using mappings that were not prescribed for your version.

Remember that the decompiled Minecraft code may not be distributed. If you wish to make mods for Minecraft that require being able to edit the base code whenever you want (you know what I mean), I highly recommend you use Fabric. It is much less burdensome and you can easily update to a newer version of Minecraft.

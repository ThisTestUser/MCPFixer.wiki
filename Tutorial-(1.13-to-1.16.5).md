**Note: VERSION refers to the version you want to decompile, like 1.13.**

## Starting Up
**This guide is for versions 1.13-1.16.5.**

The first thing you want to do is download mcp940.zip from MCP's servers. This will serve as a starting point for our custom fixes. Extract all files to a folder and open up mcp940/conf/version.cfg. Replace 9.40 with something else (e.g. 9.41) and set the client and server version to the version you want to decompile.

Then, clone MCPConfig (https://github.com/MinecraftForge/MCPConfig/tree/0cdc6055297f0b30cf3e27e59317f229a30863a6) (you MUST use this version, not the newest) and run "gradlew :VERSION:projectClientApplyPatches" (replace VERSION with your version) using a command prompt or whatever your operating system has. You should actually see the source at versions/VERSION/projects/client/src, but if you want MCP style code, keep going.

As an alternative to the above (which will take a long time), you may run gradlew :VERSION:makeSRG to get the joined.srg file and for access.txt and exceptions.txt, run gradlew :VERSION:fixAccessLevels and gradlew :VERSION:makeExceptions respectively, although both files are empty as of 1.16.5.

If you have not ran the ClientApplyPatches command, you will need to get the libraries manually. For the 3 required library JARs, you need to find config.json (same folder as joined.tsrg, at MCPConfig/versions/release/VERSION). This will give you the versions of all the libraries required (which are listed below, ignore any other libraries).

In order to find the JAR you need, you need to figure out the exact link. Example links for MCInjector and ForgeFlower are below (swap out the version number for your version):

https://maven.minecraftforge.net/net/minecraftforge/forgeflower/1.5.478.16/forgeflower-1.5.478.16.jar

https://maven.minecraftforge.net/de/oceanlabs/mcp/mcinjector/3.8.0/mcinjector-3.8.0-fatjar.jar

Note that you MUST have the correct version as specified in config.json.

For SpecialSource, you should lookup your version at maven.org, and download the shaded jar: https://repo1.maven.org/maven2/net/md-5/SpecialSource/

## JARs
First, we need to update some of the JAR files used in the process. You are removing the JARs from mcp940/runtime/bin and adding (and renaming) them from MCPConfig/build/libraries (or the location you downloaded the JARs at). You can double check if the version is correct through config.json.

* FernFlower - Replace with MCPConfig/build/libraries/net/minecraftforge/forgeflower
* MCInjector - Replace with MCPConfig/build/libraries/de/oceanlabs/mcp/mcinjector
* SpecialSource - Replace with MCPConfig/build/libraries/net/md-5/SpecialSource

The files you moved should have the same names as the files you deleted!

## Configs
For 1.15.2 and below, download the correct mappings for your version [here](http://export.mcpbot.bspk.rs/). Extract all the files to your conf folder. fields.csv, methods.csv, and params.csv should be replaced. Note that for 1.15.2, you can use 1.15.1 mappings.

For 1.16 to 1.16.4, you should use the mappings you would normally use when setting up a Forge mod. Download the Forge MDK and hop into build.gradle. Look for the mapping channel and the version. Then, use the link below and replace with your date and version. Note that the version does not have to be the one you're decompiling: The link below is actually used for Forge 1.16.4.

https://maven.minecraftforge.net/de/oceanlabs/mcp/mcp_snapshot/20201028-1.16.3/mcp_snapshot-20201028-1.16.3.zip

For 1.16.5, use the link below:

https://maven.minecraftforge.net/de/oceanlabs/mcp/mcp_snapshot/20210309-1.16.5/mcp_snapshot-20210309-1.16.5.zip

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
From MCPConfig/versions/release/VERSION, add constructors.txt.

For the patches, you will need my program (downloadable in the releases section of this repo) to reformat them to the MCP format. Run ```java -jar fixer.jar -i "YOUR_PATH/MCPConfig/versions/VERSION" -o "YOUR_PATH/mcp940/conf" -mode patch```. Make sure to check if the program is the latest version released before running the fixer.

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

In total, you should have replaced code 4 times and deleted one line. Keep in mind your indents, as your decompile.bat will fail quickly with a compile error if you don't. To be safe, copy the indent from the previous line and then type the code out.

## Conclusion
At this point, you should run decompile.bat and everything should work properly. If it didn't, that means that you probably messed up somewhere.

Note: If you encounter errors while recompiling and you do not see any "patch apply failed" errors, do **not** open an issue here. This means that there are errors with the MCP mappings you got from MCPBot, and you most likely are using mappings that were not prescribed for your version.

Remember that the decompiled Minecraft code may not be distributed. If you wish to make mods for Minecraft that require being able to edit the base code whenever you want, I highly recommend you use Fabric. It is much less burdensome and you can easily update to a newer version when needed.

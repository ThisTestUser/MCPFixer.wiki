**Note: VERSION refers to the version you want to decompile, like 1.17.**

## Starting Up
**This guide is for versions 1.17 and up, although versions after 1.19.4 may need other changes that are not addressed here.**

The first thing you want to do is download mcp940.zip from MCP's servers. This will serve as a starting point for our custom fixes. Extract all files to a folder and open up mcp940/conf/version.cfg. Replace 9.40 with something else (e.g. 9.41) and set the client and server version to the version you want to decompile.

Then, clone MCPConfig (https://github.com/MinecraftForge/MCPConfig). Then, in the main directory where build.gradle is, create a file called "gradle.properties" and paste ```MAVEN_USER=``` inside. In MCPConfig, run "gradlew :VERSION:makeObfToIntermediate" and "gradlew :VERSION:fernflowerLibrariesJoined" (replace VERSION with your version) using a command prompt or whatever your operating system has. This will get a txt file of the list of libraries required, as well as the .tsrg file that you will need for MCP later on. Do **not** delete MCPConfig until you've finished this entire tutorial. Go to MCPConfig/build/versions/VERSION/ and copy obf_to_intermediate.tsrg, as well as joined.fernflower.libs.txt to mcp940/conf.

**If you are decompiling 1.19 and above, skip the next two paragraphs.** 1.19 and above packages native libraries in JAR files that are ignored by MCP. There are also different native libraries for different operating systems, and by default your launcher will not download all of them. This makes it impractical to redirect libraries to the MCP directory.

Next, redirect the libraries inside the text file to where MCP will eventually download the libraries. This step is **optional**, but is recommended as a sanity check to ensure that all libraries were downloaded properly. To do so, replace the directory up to MCPConfig/build/libraries to mcp940/jars/libraries. For example, if the original destination ended with MCPConfig/build/libraries/com/example/1.0/example-1.0.jar, then that string should be replaced with mcp940/jars/libraries/com/example/1.0/example-1.0.jar.

One exception to the above rule is the mergetool JAR. You should keep the original path that contains MCPConfig. Also, look at any library path that contains "libraries\org\lwjgl\lwjgl". You should see that versions 3.2.1 and 3.2.2 both exist in the file. MCP will only download version 3.2.2, so redirect the older version to the original MCPConfig destination. This ends the optional step.

## Downloading Libraries
In order to decompile properly, you need to use the libraries that Forge uses for decompiling. Go to MCPConfig/versions/release/VERSION/config.json to find the versions of the JARs you need to download. The JARs you need are forgeflower and vignette (or ForgeAutoRenamingTool for 1.18 and up), the latter of which will replace SpecialSource. Use the below links to download the files, ensuring that you replace the version number with your version (you MUST use the correct version).

https://maven.minecraftforge.net/net/minecraftforge/forgeflower/1.5.498.12/forgeflower-1.5.498.12.jar

https://maven.minecraftforge.net/net/minecraftforge/lex/vignette/0.2.0.10/vignette-0.2.0.10.jar

For 1.18 and up, vignette.jar is replaced by ForgeAutoRenamingTool.jar. You can download it with the link below, but remember to replace the version number. This JAR file still replaces SpecialSource.

https://maven.minecraftforge.net/net/minecraftforge/ForgeAutoRenamingTool/0.1.17/ForgeAutoRenamingTool-0.1.17-all.jar

Once you've downloaded them, go to mcp940/runtime/bin and delete mcinjector.jar, fernflower.jar, and specialsource.jar. Rename forgeflower to fernflower.jar, vignette to vignette.jar if on the 1.17 versions, and if on 1.18+, rename ForgeAutoRenamingTool to ForgeAutoRenamingTool.jar. Then drag them inside the bin bolder.

An optional but highly recommended step is to fetch all the Minecraft libraries from the version JSON file automatically: ```java -jar fixer.jar -v "MINECRAFT_VERSION" -w "YOUR_PATH/mcp940" -mode download```. You will still need to do the rest of the steps in this section, as those libraries are not included in the version JSON file.

Go to MCPConfig/build/libraries. Copy the "ca" folder to mcp940/jars/libraries, creating the libraries foldier in mcp if it doesn't exist. In 1.18.2 and below, there should be 4 JARs inside the 1.0.0 folder that start with "java-objc-bridge". In 1.19 and above, there should be a single JAR inside the 1.1 folder.

If you are on 1.18 and above, you also need to copy the "org/jetbrains" folder in the same manner as above.

In 1.19.1 and above, you should replace some files in mcp940/runtime/bin. Delete the two jsr305 files and copy jsr305 from ```MCPConfig\build\libraries\com\google\code\findbugs\jsr305\3.0.2```. Then, download the source version from the maven repo: ```https://search.maven.org/remotecontent?filepath=com/google/code/findbugs/jsr305/3.0.2/jsr305-3.0.2-sources.jar```. Keep the new names for the files (the ones that contain 3.0.2).

## MCP Mappings
The next part is to get the MCP mappings for your version. GO to mcp940/conf, and delete the entire patches folder, exceptor.json, joined.exc, joined.srg, STATIC_METHODS.txt, as well as fields.csv, methods.csv, and params.csv. You should already have the tsrg and the libraries text file from earlier.

For the CSV files, there are two ways you can get them. The second method is recommended as it is quicker.

The first method (which is slow!) is through Forge MDK. Download Forge MDK from https://files.minecraftforge.net/net/minecraftforge/forge/ that matches your Minecraft version (any Forge version works). Once downloaded, extract and run ```gradlew setupDecompWorkspace```. This will generate the mapping files at C:/Users/USERNAME/.gradle/caches/forge_gradle/mcp_repo/net/minecraft/mapping/VERSION. Open up that zip and extract the files to the conf folder. The mappings do not currently contain any parameter information, so params.csv does not exist. Create a new txt file with only "param,name,side" (without quotes) as its contents and rename to params.csv.

The second method is through my patcher (Fixer.jar in the releases section of this repo), which you should check if you have the latest version of. You will need to download the client and server obfuscation maps, which you can find at the Minecraft wiki (https://minecraft.wiki/w/Java_Edition_VERSION) by looking for the "Obfuscation Maps" section. Download them to the conf folder in MCP as client.txt and server.txt. Once you've done that, run ```java -jar fixer.jar -c "YOUR_PATH/mcp940/conf" -mode csv```. This will generate all 3 CSV files, including params.csv.

For the patches, you will need my patcher (Fixer.jar) to reformat them to the MCP format. Run ```java -jar fixer.jar -i "YOUR_PATH/MCPConfig/versions/release/VERSION" -o "YOUR_PATH/mcp940/conf" -mode patch```. Once again, you need to make sure that the patcher is the latest version available.

The following steps involve patching the code and config used to run MCP. This is necessary since the JARs used for decompiling and remapping now accept tsrgs instead of srgs. It is highly recommended to use Notepad++.

## mcp.cfg
This file is located at mcp940/conf/mcp.cfg.

Find ```[EXCEPTOR]```. Add the following below:

```
XClientMappings = %(DirConf)s/obf_to_intermediate.tsrg
XServerMappings = %(DirConf)s/obf_to_intermediate.tsrg
XClientLibPath  = %(DirConf)s/joined.fernflower.libs.txt
XServerLibPath  = %(DirConf)s/joined.fernflower.libs.txt
```

Find ```jsr305/```. There should be 2 results. Add ```;%(DirJars)s/libraries/ca/weblite/java-objc-bridge/1.0.0/java-objc-bridge-1.0.0.jar``` to the end of both lines. If on 1.18+, **also** append ```;%(DirJars)s/libraries/org/jetbrains/annotations/23.0.0/annotations-23.0.0.jar``` to the end of both lines. **Note:** Check MCPConfig/versions/release/VERSION/config.json again for the specific version of objc-bridge and annotations, as they may be different from here. Also check the version of jsr305 and change that as well for both results.

Search for ```IgnorePkg```. Delete com from that list.

Delete the line starting with ```UpdateUrl```.

Find ```SpecialSource```, below the section that starts with ```[COMMANDS]```. Currently it links to specialsource.jar, so change it to vignette.jar if on 1.17.x, otherwise change it to ForgeAutoRenamingTool.jar for 1.18+. MCInjector has no replacement, so it isn't necessary to change the line above.

Find ```CmdSS```. For **1.17.x only**, replace everything after the equals sign with ```%s -jar %s --jar-in {input} --jar-out {output} --mapping-format tsrg2 --mappings {mappings} --fernflower-meta --cfg {libraries} --create-inits --fix-param-annotations```.

If your version is **1.18+**, replace everything after the equals sign (in CmdSS) with ```%s -jar %s --input {input} --output {output} --map {mappings} --cfg {libraries} --ann-fix --ids-fix --src-fix --record-fix```.

CmdSSReobf doesn't need to be modified, as reobfuscating isn't possible anyways.

Find ```CmdFernFlower```. For **1.17.x only**, **Replace** (as in overwrite, so delete everything after first) everything after ```-jvn=1``` with ```-isl=0 -iib=1 -log=TRACE -cfg {libraries} {input} {output}```. For **1.18+**, the replacement script is ```-isl=0 -iib=1 -bsm=1 -dcl=1 -log=TRACE -cfg {libraries} {input} {output}```. Remember that ```-jvn=1``` should still exist in the command.

Find ```CmdRecomp```. Look for two instances of 1.8, and replace with 16 for 1.17.x, or 17 if on 1.18+. This indicates that the resulting class files will require the correct version of Java to use.

Even though 1.8 also appears in CmdRecompScala, you don't need to change it, as it isn't used anyways.

## commands.py
This file is located at mcp940/runtime/commands.py. Remember that indentations are important in Python, so do not mess them up!

Find ```self.checkcommand('mcinjector', '%s --version' % self.exceptor, java=True)```. Delete this line and the if statement above. 

For 1.18+, find ```self.checkcommand('specialsource', '%s --version' % self.specialsource, java=True)```, and also delete that line and the line above.

Find ```self.has_srg = False```. Change False to True.

For 1.18+, delete the line ```jarslwjgl.append(os.path.join(self.dirjars,self.mcLibraries['jinput']['filename']))```.

Find and delete ```jarslwjgl.append(os.path.join(self.dirjars,self.mcLibraries['lwjgl_util']['filename']))```.

Find ```# HINT: We read keys relevant to exceptor```. Add the following lines below:

```
self.xclientmappings = os.path.normpath(config.get('EXCEPTOR', 'XClientMappings'))
self.xservermappings = os.path.normpath(config.get('EXCEPTOR', 'XServerMappings'))
self.xclientlibpath = os.path.normpath(config.get('EXCEPTOR', 'XClientLibPath'))
self.xserverlibpath = os.path.normpath(config.get('EXCEPTOR', 'XServerLibPath'))
```

Find ```self.has_exc = False```. Change False to True.

Find ```def applyss(```. A couple of changes are needed in this function for this to work:

Find ```cplk = {CLIENT: self.``` (right below def applyss) and paste the following lines above:

```
mapping = {CLIENT: self.xclientmappings, SERVER: self.xservermappings}
libpath = {CLIENT: self.xclientlibpath, SERVER: self.xserverlibpath}
```

Find ```out_jar = {CLIENT: self.rgclient```. Replace the entire line with ```out_jar = {CLIENT: self.xclientout, SERVER: self.xclientout}[side]```. Normally, MCP would apply SpecialSource and then pass the output to MCInjector, but here we are directly passing the output to FernFlower.

**Scroll down to** ```if srg_names:``` a few lines below (do not use find, there are multiple results). Delete the entire if statement and the else that is after it. You should have deleted 6 lines. Then delete the 2 lines where ```identifier``` and ```srg``` are set below.

Right below are 2 lines that start with ```sscp =```. Delete both.

The line right below should start with ```forkcmd = cmd.format(classpath=sscp,```. Replace the entire line with ```forkcmd = cmd.format(input=in_jar, output=out_jar, mappings=mapping[side], libraries=libpath[side])```.

Delete the 4 lines under the forkcmd line you just modified.

**Scroll down to** ```self.runcmd(forkcmd)``` (once again, do not search), and delete 3 lines below, starting from the if statement. Do not delete the runcmd line.

Find ```def applyff(self, side):```. Make the following changes:

Below the line ```pathsrclk =```, add ```libpath = {CLIENT: self.xclientlibpath, SERVER: self.xserverlibpath}```.

**Scroll down to** ```forkcmd =``` a few lines below. Replace the entire line with ```forkcmd = self.cmdfernflower.format(input=ffinput[side], output=pathsrclk[side], libraries=libpath[side])```.

Now search for ```if pkglk[side]:```. This is where package-info.class is added, but after 1.17, that was removed. Change the line to ```if False:```.

Search for ```def process_rename(self, side):```. Scroll down a bit until you see ```regexps = {```. The mapping format has changed since the switch to Mojang mappings, so replace the 3 lines below with the following (make sure the indents are correct):

```
'methods': re.compile(r'm_[0-9]+_'),
'fields': re.compile(r'f_[0-9]+_'),
'params': re.compile(r'p_[0-9]+_'),
```

Scroll down a bit more until you find ```# HINT: update reobf srg```. Delete the two ```updatefile``` lines that are below the comment, which should contain ```reoblk``` and ```excmeta```, respectively.

If your default Java installation is not Java 16, you will need it to recompile correctly. Follow the below instructions for **1.17.x only**. Instructions for 1.18+ will be right below.

First, download JDK 16 (preferably the compressed archive), and keep in mind the location where you extracted it.

Then, find ```self.cmdrecomp =```, and above it, define a new variable by adding in a line, replacing YOUR_JDK_PATH with the path to JDK 16:

```self.cmdjavac116 = r'"YOUR_JDK_PATH\bin\javac"'```

Note that the 'r' is not a typo and is used to prevent Python from seeing the character ```\b```.

Now, go back to the ```self.cmdrecomp``` line, and where you see ```% self.cmdjavac```, replace it with ```% self.cmdjavac116```.

**This ends the instructions for replacing with Java 16 for 1.17.**

For 1.18+, not only is Java 17 needed, the entire installation needs to be pointed to Java 17. Download JDK 17 and search for ```self.cmdjavac =```, replacing that with ```self.cmdjavac = r'"YOUR_JDK_PATH\bin\javac"'```, where YOUR_JDK_PATH with the path to Java 17. Now go to ```self.cmdjava =``` and replace that with ```self.cmdjava = r'"YOUR_JDK_PATH\bin\java"'```, also setting your Java path.

Lastly, for 1.18+, the JAR signature needs to be removed before decompilation. Search for ```c = zip_in.read(i.filename)``` and add the following four lines below (the indents should match what is shown here):

```
if i.filename == 'META-INF/MANIFEST.MF':
    c = 'Manifest-Version: 1.0\nMain-Class: net.minecraft.client.Main\n\n'
if i.filename.startswith('META-INF/MOJANGCS'):
    continue
```

For 1.19 and above, find `if not os.path.exists(self.dirnatives):` and comment out that line and two lines below.

If in 1.19.1 and above, search and replace 3.0.1 with 3.0.2. There should be one match.

## mcp.py
This file is located at mcp940/runtime/mcp.py.

Find ```Creating SRGs```. Delete that line and the line below.

Find ```Applying MCInjector```. Delete that line and 3 lines below. The last line deleted should have ```createclssrg``` in it.

## Conclusion
**Notice:** In 1.18.x, there may be some recompilation issues, both in the IDE and the compiler via the MCP script. I managed to to fix the IDE issue (which occurred in ScheduledTick) by commenting the broken line and then quickly uncommenting it. There is no issue in the code to be fixed.

At this point, you should run decompile.bat and everything should work properly. If it didn't, that means that you probably messed up somewhere. Note that starting from 1.18, the MCP compiler may fail, but the code will still work in Eclipse.

Since the official mappings were used, there should be no issues with the resulting code, provided you configured your IDE to use the correct Java version.

Remember that the decompiled Minecraft code may not be distributed. If you wish to make mods for Minecraft that require being able to edit the base code whenever you want, I highly recommend you use Fabric. It is much less burdensome and you can easily update to a newer version when needed.
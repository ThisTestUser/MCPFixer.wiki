**Note: VERSION refers to the version you want to decompile, like 1.13.**

## Starting Up
**This guide is for versions 1.17 and up, although versions after 1.17.1 may not work.**

The first thing you want to do is download mcp940.zip from MCP's servers. This will serve as a starting point for our custom fixes. Extract all files to a folder and open up mcp940/conf/version.cfg. Replace 9.40 with something else (e.g. 9.41) and set the client and server version to the version you want to decompile.

Then, clone MCPConfig (https://github.com/MinecraftForge/MCPConfig) and run "gradlew :VERSION:projectClientApplyPatches" and "gradlew :VERSION:fernflowerLibrariesJoined" (replace VERSION with your version) using a command prompt or whatever your operating system has. This will get a txt file of the list of libraries required, as well as the .tsrg file that you will need for MCP later on. Go to MCPConfig/build/versions/VERSION/ and copy obf_to_intermediate.tsrg, as well as joined.fernflower.libs.txt to mcp940/conf.

Next, redirect the libraries inside the text file to where MCP will eventually download the libraries. This step is **optional**, but is recommended as a sanity check to ensure that all libraries were downloaded properly. To do so, replace the directory up to MCPConfig/build/libraries to mcp940/jars/libraries. For example, if the original destination ended with MCPConfig/build/libraries/com/example/1.0/example-1.0.jar, then that string should be replaced with mcp940/jars/libraries/com/example/1.0/example-1.0.jar.

One exception to the above rule is the mergetool JAR. You should keep the original path that contains MCPConfig. Also, look at any library path that contains "libraries\org\lwjgl\lwjgl". If there are duplicate versions (for 1.17-1.17.1, both 3.2.1 and 3.2.2 exist), MCP will only download the latest version (this doesn't cause any issues), so redirect the older version to the original MCPConfig destination. This ends the optional step.

## Downloading Libraries
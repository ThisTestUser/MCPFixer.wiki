**Note: VERSION refers to the version you want to decompile, like 1.13.**

## Starting Up
**This guide is for versions 1.17 and up, although versions after 1.17.1 may not work.**

The first thing you want to do is download mcp940.zip from MCP's servers. This will serve as a starting point for our custom fixes. Extract all files to a folder and open up mcp940/conf/version.cfg. Replace 9.40 with something else (e.g. 9.41) and set the client and server version to the version you want to decompile.

Then, clone MCPConfig (https://github.com/MinecraftForge/MCPConfig) and run "gradlew :VERSION:projectClientApplyPatches" and "gradlew :VERSION:fernflowerLibrariesJoined" (replace VERSION with your version) using a command prompt or whatever your operating system has. This will get a txt file of the list of libraries required, as well as the .tsrg file that you will need for MCP later on.
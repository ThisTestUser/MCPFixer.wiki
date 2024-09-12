## Mojang Mappings Below 1.17
Mojang started to release obfuscation maps from 1.14.4. However, my tutorial uses MCP mappings until 1.17. For all versions above 1.14.4 except 1.16.5, follow the below steps to use the official Mojang mappings instead. For 1.16.5 only, follow the tutorial from 1.17 to 1.20.4, except that you do not add the java-objc-bridge library.

Go through the tutorial for 1.13 to 1.16.5 as usual. However, at the config part, do not download MCP mappings. Instead, clone the latest version of MCPConfig and run ```gradlew :VERSION:makeObfToIntermediate``` (replace VERSION) to get obf_to_intermediate.tsrg. Then, move that file to mcp940/conf. Note that this does not replace joined.tsrg or any other files you moved from the old version of MCPConfig.

You will also need the client and server obfuscation maps, which you can find at the Minecraft wiki (https://minecraft.wiki/w/Java_Edition_VERSION) for your version. Move them both to mcp940/conf also.

To generate the CSV files, run ```java -jar fixer.jar -c "YOUR_PATH/mcp940/conf" -mode csv```. Now, your decompiled Minecraft code will have Mojang mappings for fields and methods. This method will not allow you to use the Mojang mappings for classes, as the MCP names are defined in the joined.tsrg file as well as the patch files.

## Decompiling Snapshots
The tutorial pages provided do not officially support snapshot or pre-release versions. However, you can get it to work with a few extra steps.




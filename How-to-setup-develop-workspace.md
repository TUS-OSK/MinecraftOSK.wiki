# premise
## Development environment
- IDE
 - IntellijIDEA 14.1.1
- JavaSDK
 - jdk1.8.0_45
   - set JAVA_HOME with short path
     - example "C:\PROGRA~1\Java\jdk1.8.0_45"
- Minecraft
 - 1.8

# first
Download files
- [Minecraft Forge 1.8-11.14.1.1334-src](http://files.minecraftforge.net/)

Unzip to "/MinecraftOSK/OSKMod"

open with cmd and run under commands
- gradlew setupDecompWorkspace
- gradlew setupDevWorkspace ideaModule
- gradlew idea

# second
Open "/MinecraftOSK/OSKMod/OSKMod.ipr" with IDEA

Run command "gradlew genIntellijRuns" in cmd

Return IDEA and reload project

If IDEA ask to import build.gradle, follow message

# third
Make under folders at "/MinecraftOSK/OSKMod/"
- run
 - client
 - server

Setting IDEA "Run/Debug Configurations => Application => Minecraft client/Minecraft server => working directory => "eclipse"" to "run\client"/"run\server"

Setting IDEA Project SDK to jdk1.8.0_45 and Project Language level to 8 at "Project Structure => Project Settings => Project"

Delete folder at "OSKMod/eclipse" without "/.metadata"

Delete folder at "OSKMod/src/main/java/com/exsample"

Run "Debug 'Minecraft Client'" in IDEA

If OSKCore exist in Mod option, setup is complete
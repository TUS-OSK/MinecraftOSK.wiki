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

Unzip to "<anyprace>\OSKMod"

open with cmd and run under commands
- gradlew setupDecompWorkspace
- gradlew setupDevWorkspace ideaModule
- gradlew idea

copy all files to "MinecraftOSK\OSKMod"(cloned repository) without "OSKMod.iml", "OSKMod.ipr", "\src\main\resources\mcmod.info"

# second
Open "/MinecraftOSK/OSKMod/OSKMod.ipr" with IDEA

Press Alt+F12 and Run command "gradlew genIntellijRuns"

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
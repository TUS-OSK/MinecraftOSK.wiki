# 前提
## 開発環境
- IDE
 - IntellijIDEA 14.1.1
- JavaSDK
 - jdk1.8.0_45
   - set JAVA_HOME with short path
     - 例: "C:\PROGRA~1\Java\jdk1.8.0_45"
- Minecraft
 - 1.8

## 手順
以下をダウンロード
- [Minecraft Forge 1.8-11.14.1.1334-src](http://files.minecraftforge.net/)

"(anyprace)\OSKMod" に解凍

コマンドプロンプトで開き、以下のコマンドを実行
- gradlew setupDecompWorkspace
- gradlew setupDevWorkspace ideaModule
- gradlew idea

"OSKMod.iml", "OSKMod.ipr", "\src\main\resources\mcmod.info"以外のファイルを"MinecraftOSK\OSKMod"(クローンしたレポジトリ)へコピー

IDEAで"/MinecraftOSK/OSKMod/OSKMod.ipr"を開く

Alt+F12を押し、"gradlew genIntellijRuns"と書いて実行

プロジェクトをリロード

もしIDEAがbuild.gradleをインポートするか聞いてきたら、それに従う

"/MinecraftOSK/OSKMod/"以下に次のようにフォルダを作る
- run
 - client
 - server

IDEAで、"Run/Debug Configurations => Application => Minecraft client/Minecraft server => working directory"のeclipse"をそれぞれ"run\client"、"run\server"に変える

"Project Structure => Project Settings => Project"の"Project SDK"を"jdk1.8.0_45"に、"Project Language level"を"8"に設定

"OSKMod/eclipse"を"/.metadata"以外全て消す

"OSKMod/src/main/java/com/exsample"を消す

IDEAで"Debug 'Minecraft Client'"を実行

Mod optionの中にOSK Modの項目があれば、完了
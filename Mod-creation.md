# How to create mod
Inside your HarmonyLua there is "mods" folder, create folder of your mod in this folder<br>
In folder of your mod, create file `info.json` with data for your mod
```json
{ 
 "Author": "Rost", 
 "Name": "Example Mod", 
 "GUID": "rost.moment.unity.examplemod", 
 "Version": "0.1" 
}
```
What this values mean?<br>
    * Author - author of mod<br>
    * Name - name of your mod<br>
    * GUID - unique id of your mod<br>
    * Version - version of your mod<br>

Also create `main.lua` in this folder, it will be entry point<br>
Structure should be something like this (regarding the game folder)
```ascii
BepInEx/
├─ plugins/
│  ├─ HarmonyLua/
│  │  ├─ Mods/
│  │  │  ├─ Your Mod/
│  │  │  │  ├─ info.json
│  │  │  │  ├─ main.lua

```

# How to write code? 
For writing code firstly you need to download IDE --- program for coding, technically you can do it in notepad, but it's not best option<br>
You can choose any, but I would recommend to use any of this:<br>
    1. Visual studio (universal, works with any language, for Lua it has [Lua](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) and [EmmyLua](https://marketplace.visualstudio.com/items?itemName=tangzx.emmylua) extensions)<br>
    2. Sublime Text (works really fast, but not so universal as Visual Studio)<br>
    3. Notepad++ (doesn't have lot of things, but faster than any others, good for quick editing)<br>

After installing IDE, write Lua code using HarmonyLua instructions and Lua syntax<br>
For learning Lua use Google

# Where to find HarmonyLua functions?
In this wiki!<br>
It has description and example for every function that HarmonyLua has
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
Also create `main.lua` in this folder, it will be entry point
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
# Base main script
All this code should be written in `main.lua` file<br>
It can be separated into few files, but `main.lua` is entry point<br>
Base `main.lua` code:
```lua
function Awake()
    print("Awake")
end
function Start()
    print("Start")
end
function Update()
    print("Update")
end
```
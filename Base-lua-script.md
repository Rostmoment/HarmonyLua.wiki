# Base main script
The `main.lua` file is the entry point of the project<br>
All basic logic should be located in it<br>
If necessary, the code can be split into several files and linked to `main.lua`, but this is a more complex topic that we will return to later
Base `main.lua` code:
```lua
function Awake()
    print("Awake")
end

function Update()
    print("Update")
end

function Start()
    print("Start")
end

```

# When this functions calls?
`Awake`:<br>
    -When called: when loading the mod, before starting the game<br>
    -Basic usage: initialising variables, preparing data, configuring the environment<br>

`Start`:<br>
    
***
-When called: only on the first frame, before the first `Update` call<br>
    -Basic usage: configuring objects, launching logic that should be executed once<br>

`Update`:<br>
    -When called: every frame of the game<br>
    -Basic usage: input processing, status updates, real-time actions<br>
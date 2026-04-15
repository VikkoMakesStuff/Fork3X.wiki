PS: If you have no ideas on how you change options in Fork3X, it's the script named "Options" in Fork3X's files. Just double click the script in order to open it.

# [DEPRECATED] Communication

<details><summary>This category is deprecated. Click here to check its options</summary>

## WebhookModule
**Type:** *{}*

Module that handles webhook communication. It may get deprecated in the future as it isn't a necessary option for moderation.

**Default:** `require(Tool:WaitForChild("Libraries"):WaitForChild("CommunicationBridge"))`

</details>

# Security

## LagFriendlyPartLimit

**Type:** *number*

Defines the number of lag-friendly elements (parts with particle emitters or unanchored parts) Fork3X before flagging the action as a bad behaviour.

**Default:** `math.huge`

## DisallowHumanoidUngrouping

**Type:** *boolean (true or false)*

Determines whether Fork3X flags ungrouping a model that contains a humanoid as a bad behaviour. Enabling this prevents trolls from ungrouping players or NPCs in order to create a death loop.

**Default:** `false`

## MaxNormalMeshSize

**Type:** *number*

When the user is changing the size of a **normal mesh (block, sphere, etc... anything that's not "File")**, Fork3X makes sure that the estimated mesh's size (obtained by doing the mesh's size * the part's size) isn't greater than ± the given value when TriggerBadBehaviorForNormalMeshes is set to `true`.

This prevents users from creating visual glitches by putting meshes to immoderate sizes.

**Default:** `10240`

## TriggerBadBehaviorForNormalMeshes
**Type:** *boolean*

Determines whether Fork3X should flag a mesh resize that's beyond the MaxNormalMeshSize setting as a bad behaviour.

**Default:** `false`

## MaxFileMeshSize

**Type:** *number*

When the user is changing the size of a **file mesh**, make sure that the estimated mesh's size isn't greater than ± the given value when TriggerBadBehaviorForFileMeshes is set to `true`.

The mesh's estimated size will be accurate to the actual size when BetterMeshSizeControl is enabled. When not applicable, Fork3X will estimate the size as the mesh's size * 2048 (2048 being the biggest size a part can have).

## TriggerBadBehaviorForFileMeshes

**Type:** *boolean*

Determines whether Fork3X should flag a mesh resize that's beyond the MaxFileMeshSize setting as a bad behaviour.

**Default:** `false`

## BlacklistImages

**Type:** *boolean*

When enabled, Fork3X will fire the function BadBehaviorFunction (it's a setting) to make sure the submitted image is safe.

By default, it should block most images that are typical from DDoS attacks.

**Default:** `false`

## **[DEPRECATED]** OnlySelectInWorkspace

**Type:** *boolean*

> [!WARNING]
> As forementioned, OnlySelectInWorkspace has been superseded by GetScope (to give a location according to the player who uses the building tools) and AllowedLocations (that also allows other, definite locations to be used instead).
> <br /><br />You can substitute `OnlySelectInWorkspace = true` with: <br /><br />
> **GetScope:**
> ```luau
> GetScope = function(Player) 
> 	return workspace
> end
> ```
> **AllowedLocations:**
> ```luau
> AllowedLocations = {workspace} 
> ```
> Be reassured that OnlySelectInWorkspace will always remain functional.

When enabled, Fork3X will perceive any attempt of applying changes to modify objects out of Workspace (your world, this is where you put your parts) as a bad behaviour.

Although it may seem like a helpful feature, it has caused a lot of issues in the past, hence why it is disabled by default. If, when enabling this, your building tools cause issues, please fill in an issue so I can try to fix this issue.

**Default:** `false`

## GetScope

**Type:** *function*
```luau
GetScope: (Player: Player) -> Instance
```

This function returns the place where the building tools will be able create, select, or find objects in the explorer. In v3.2.1, an optional Player argument has been added to simplify the use of this function.

If you have content that's essential for the game's proper functioning, you might want to create a folder in which the builds' parts will be put, and change workspace to workspace[NAME OF YOUR FOLDER] (NAME OF YOUR FOLDER is the name you gave to the folder).

Note that some parts of the building tools still didn't get converted to respect this setting. This issue should be gone in v3.2.1.

> [!CAUTION]
> As forementioned, this function should be able to work on the client **AND on the server as well!!!** Remember to use `RunService:IsServer()` to adapt your code depending on whether the function is called by the server. <br /><br />If your code absolutely cannot run on the server, you must create a *LocalScript* on the client that will run your code (`RemoteFunction.OnClientInvoke = YOUR_CURRENT_FUNCTION`), and put a *RemoteFunction* in ReplicatedStorage that will be in measure of sharing the result of the function.<br /><br />Note this solution is **slow**, so always attempt to find a workaround instead of using this procedure.

**Default:** 
```luau
function(Player)
	return workspace
end,
```

## AllowedLocations

**Type: table ({})** 
```luau
AllowedLocations: { [number]: string }
```

This setting allows fixed locations to be whitelisted by Fork3X, compared to GetScope which, as a function, can return a different location according to various factors.

**Default:** {}

# Modifications

## CustomCoreFunctions

**Type: dictionary ( {["foo"] = any} )** 
```luau
--						              function with Core 
--						              ↓ module as 1st argument  			↓ Keybind (optional 2nd value)
CustomCoreFunctions: { [string]: { [number]: (Core, any) -> any | Enum.KeyCode | string | { Enum.KeyCode | string } } }
```

Adds or modifies the given functions to the Core module in a more intuitive way than CustomCoreConnections, which runs a function that interacts directly with the Core module and so may not be very intuitive in order to add or modify functions in it.

As highlighted by the option's type, the option expects the following when adding a function:
- **The function's name as a key:** If you're looking to **add** a function, make sure this name isn't already used by the Core module. Else, the tools may not work properly.
- **A table as a value, with the following inside:**
> - **A function at the first index, with the Core module as the first argument.** The other arguments can be anything and can be as many as needed. Feel free to explore the Core module and see if there might be anything useful to your function.
> - **An optional hotkey at the second index.** It can be the key's KeyCode Enum (Enum.KeyCode[KEY]) or name (KEY), or a table with multiple KeyCode Enums or names. Using Shift or Ctrl as a key name will directly assign both left and right keys.

Here is an example of a simple function:
```luau
CustomCoreFunctions = {
	SayHi = {
		-- Function
		function(Core)
			print("hi")
		end,

		-- Keybind
		{"Shift", "E"}
	}
},
```

Putting this as the CustomCoreFunctions setting will print "hi" whenever a player presses Shift and E at the same time.

If you're willing to **run** code inside the Core module, prefer using `CustomCoreConnections`, which runs a function with the Core module as the first argument and lets complete freedom to the developer(s) to modify the Core module

**Default:** {}

## CustomCoreConnections

**Type: function** 
```luau
CustomCoreConnections: (Core: {}, any)
```

A function the Core module runs after initialisation. This allows the developer(s) to have direct access to the Core module, which can be extremely useful to bind actions to what happens in the Core module ([LPI](https://www.roblox.com/games/391104146)'s sound when selecting objects e. g.)

Although it may be tempting to add or/and modify functions thanks to CustomCoreConnections, using CustomCoreFunctions in tandem to this may be cleaner and more intuitive. However, if you're looking to use local variables with custom functions, CustomCoreConnections may be a better option.

**Default:**
```luau
CustomCoreConnections = function(Core)
end,
```

## [SUPERSEDED] ExtraSyncAPIFunctions

> [!WARNING]
> Starting from v3.2.2, ExtraSyncAPIFunctions has been superseded by CustomSyncModuleFunctions (to modify the available actions WITH complete access to the SyncModule, which used to be impossible before) and CustomSyncModuleConnections (to run a function inside the SyncModule, useful for BTools logs), and should no longer be used in new works
><br /><br />Reminder that to prevent false positives, glitches, and such, any object created by Fork3X must be added to the (SyncModule.)CreatedInstances and (SyncModule.)LastParents tables. This is **impossible** with ExtraSyncAPIFunctions, ending up into unsatisfying and buggy results. This is why this function has been superseded with a more viable alternative.

**Type: dictionary ( [FUNCTIONNAME] = function )** 
```luau
ExtraSyncAPIFunctions: { [string]: (Player: Player, Security: {}, any) }
```

Adds new functions to the available SyncAPI's actions (aka the function that runs when invoking the SyncAPI `BindableFunction`). The function's name is the key (the FUNCTIONNAME in the type), and the function must be set as the value. When run, both first arguments will automatically be the current Player and the Security module. 

**Default:**
```luau
ExtraSyncAPIFunctions = {},
end,
```

## [SUPERSEDED] ExtraSyncAPIFunctions

> [!WARNING]
> Starting from v3.2.2, ExtraSyncAPIFunctions has been superseded by CustomSyncModuleFunctions (to modify the available actions WITH complete access to the SyncModule, which used to be impossible before) and CustomSyncModuleConnections (to run a function inside the SyncModule, useful for BTools logs), and should no longer be used in new works
><br /><br />Reminder that to prevent false positives, glitches, and such, any object created by Fork3X must be added to the (SyncModule.)CreatedInstances and (SyncModule.)LastParents tables. This is **impossible** with ExtraSyncAPIFunctions, ending up into unsatisfying and buggy results. This is why this function has been superseded with a more viable alternative.

**Type: dictionary ( [FUNCTIONNAME] = function )** 
```luau
ExtraSyncAPIFunctions: { [string]: (Player: Player, Security: {}, any) }
```

Adds new functions to the available SyncAPI's actions (aka the function that runs when invoking the SyncAPI `BindableFunction`). The function's name is the key (the FUNCTIONNAME in the type), and the function must be set as the value. When run, both first arguments will automatically be the current Player and the Security module. 

**Default:**
```luau
ExtraSyncAPIFunctions = {},
end,
```

## [UNAVAILABLE] CustomSyncModuleFunctions

> [!NOTE]
> This option is going to be added in v3.2.2, which hasn't released. It isn't available at the moment.

**Type: dictionary ( {[FUNCTIONNAME] = any} )** 
```luau
CustomSyncModuleFunctions: { [string]: ( SyncModule: {}, any ) }
```

Adds new functions to the available SyncAPI's actions (aka the function that runs when invoking the SyncAPI `BindableFunction`). The function's name is the key (the FUNCTIONNAME in the type), and the function must be set as the value. When run, the first argument will automatically be the SyncModule.

When creating a function here, always make sure of the following:

- **To prevent bugs, anything created by Fork3X must be tracked.** This can be done by adding the object into the SyncModule.CreatedInstances and SyncModule.LastParents dictionaries.
> - To insert an object into the SyncModule.CreatedInstances dictionary, do `SyncModule.CreatedInstances[Object] = Object`. This means the object must be the key and the value as well.
> - To insert an object into the SyncModule.LastParents dictionary, do `SyncModule.LastParents[Object] = Object.Parent`. This means the object must be the key and its parent the value.
- **If necessary and according to the context, always run the following code at the start of the code:**
```luau

-- Check if items modifiable (can be anything)
if not SyncModule.CanModifyItems(Items) then
	return
end

-- Check if parts intruding into private areas (if there are parts)
local Parts = SyncModule.GetPartsFromSelection(Items)
local AreaPermissions = SyncModule.Security.GetPermissions(SyncModule.Security.GetSelectionAreas(Parts), SyncModule.Player)

if SyncModule.Security.ArePartsViolatingAreas(Parts, SyncModule.Player, true, AreaPermissions) then
	return
end

```

**Default:**
```luau
CustomSyncModuleFunctions = {},
end,
```

## [UNAVAILABLE] CustomSyncModuleConnections

> [!NOTE]
> This option is going to be added in v3.2.2, which hasn't released. It isn't available at the moment.

**Type: function** 
```luau
CustomSyncModuleConnections: (SyncModule: {}, any)
```

A function the SyncModule runs after initialisation. This allows the developer(s) to have direct access to the SyncModule, which can be extremely useful to bind actions to what happens in the SyncModule.

A common use case is to make a BTools Log. Thanks to the SyncModule.OnActionTriggered Signal, the CustomSyncModuleConnections function can know when, which and how a function was run, allowing the server to accurately track what happens and so keep track on what happens.

Although it may be tempting to add or/and modify functions thanks to CustomSyncModuleConnections, using CustomSyncModuleFunctions in tandem to this may be cleaner and more intuitive. However, if you're looking to use local variables with custom functions, CustomSyncModuleConnections may be a better option.

**Default:**
```luau
CustomSyncModuleConnections = function(SyncModule)
end,
```

---

This wiki page is still in development! New options will get added in the future, so be patient. If you want to contribute, feel free to create a thread in Discussions -> Wiki!
PS: If you have no ideas on how you change options in Fork3X, it's the script named "Options" in Fork3X's files. Just double click the script in order to open it.

## [DEPRECATED] Communication

<details><summary>This category is deprecated. Click here to check its options</summary>

### WebhookModule
**Type:** *{}*

Module that handles webhook communication. It may get deprecated in the future as it isn't a necessary option for moderation.

**Default:** `require(Tool:WaitForChild("Libraries"):WaitForChild("CommunicationBridge"))`

</details>

## Security

### LagFriendlyPartLimit

**Type:** *number*

Defines the number of lag-friendly elements (parts with particle emitters or unanchored parts) Fork3X before flagging the action as a bad behaviour.

**Default:** `math.huge`

### DisallowHumanoidUngrouping

**Type:** *boolean (true or false)*

Determines whether Fork3X flags ungrouping a model that contains a humanoid as a bad behaviour. Enabling this prevents trolls from ungrouping players or NPCs in order to create a death loop.

**Default:** `false`

### MaxNormalMeshSize

**Type:** *number*

When the user is changing the size of a **normal mesh (block, sphere, etc... anything that's not "File")**, Fork3X makes sure that the estimated mesh's size (obtained by doing the mesh's size * the part's size) isn't greater than ± the given value when TriggerBadBehaviorForNormalMeshes is set to `true`.

This prevents users from creating visual glitches by putting meshes to immoderate sizes.

**Default:** `10240`

### TriggerBadBehaviorForNormalMeshes
**Type:** *boolean*

Determines whether Fork3X should flag a mesh resize that's beyond the MaxNormalMeshSize setting as a bad behaviour.

**Default:** `false`

### MaxFileMeshSize

**Type:** *number*

When the user is changing the size of a **file mesh**, make sure that the estimated mesh's size isn't greater than ± the given value when TriggerBadBehaviorForFileMeshes is set to `true`.

The mesh's estimated size will be accurate to the actual size when BetterMeshSizeControl is enabled. When not applicable, Fork3X will estimate the size as the mesh's size * 2048 (2048 being the biggest size a part can have).

### TriggerBadBehaviorForFileMeshes

**Type:** *boolean*

Determines whether Fork3X should flag a mesh resize that's beyond the MaxFileMeshSize setting as a bad behaviour.

**Default:** `false`

### BlacklistImages

**Type:** *boolean*

When enabled, Fork3X will fire the function BadBehaviorFunction (it's a setting) to make sure the submitted image is safe.

By default, it should block most images that are typical from DDoS attacks.

**Default:** `false`

### **[DEPRECATED]** OnlySelectInWorkspace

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
> Be reassured that OnlySelectInWorkspace will always be functional.

When enabled, Fork3X will perceive any attempt of applying changes to modify objects out of Workspace (your world, this is where you put your parts) as a bad behaviour.

Although it may seem like a helpful feature, it has caused a lot of issues in the past, hence why it is disabled by default. If, when enabling this, your building tools cause issues, please fill in an issue so I can try to fix this issue.

**Default:** `false`

### GetScope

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

### AllowedLocations

**Type: table ({})** 
```luau
AllowedLocations: { [number]: string }
```


---

This wiki page is still in development! New options will get added in the future, so be patient. If you want to contribute, feel free to create a thread in Discussions -> Wiki!
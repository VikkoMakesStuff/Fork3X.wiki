If you hoped to find out more about Fork3X here, you can find everything in the README.

# Getting Fork3X

Due to the current state of Roblox's toolbox moderation, Fork3X cannot bring patches at ease without potentially disruptive waits. Two solutions exist in order to install Fork3X:

## On GitHub (plugin and in-game):

### 1. Find the release you want

The best release is always the one you'll find at Fork3X's main page. It should be located on the right panel as shown here:

<img width="330" height="597" alt="SelectRelease" src="https://github.com/user-attachments/assets/65ee93d5-d4bb-41df-82bb-5a1b3bb03858" />

### 2. Install the file you need

Once you press the latest release, go at the bottom of it, and you'll find three files. These are the following:

- On older versions, these are Fork3XvXXXTools, Fork3XvXXXPlugin and Fork3XvXXXTestPlace.
- On newer versions, these are Fork3XvXXXTools, Fork3XvXXXPlugin and Fork3XvXXXTestPlace.

<img width="928" height="342" alt="InstallFile" src="https://github.com/user-attachments/assets/9936cdff-7618-4aab-92cd-9478c62e91ae" />

→ Install Fork3XvXXXTools/Fork3XvXXXTools if you want to use Fork3X as a tool for your game

→ Install Fork3XvXXXPlugin/Fork3XvXXXPlugin if you want to use Fork3X as a plugin for your game

→ If you're just looking to test Fork3X, install Fork3XvXXXTestPlace/Fork3XvXXXTestPlace and open it with Roblox Studio. There is also the same test place on Roblox [here](https://www.roblox.com/join/ix61y).

### 3. Inserting Fork3X in your game (also necessary for plugin)

For further manipulations, it is necessary to insert the tools inside a game.

This can be done by opening a place and right clicking where you want to place Fork3X. Navigate to Insert → Import Roblox Model, then find the file you just installed (it's in Downloads) to insert it in your Roblox game.

<img width="454" height="540" alt="Insert" src="https://github.com/user-attachments/assets/6f129f73-0a8a-4727-967f-44010ee8dfd6" />

***
If done correctly, this should appear in your game like this:
***

<img width="448" height="313" alt="Inserted" src="https://github.com/user-attachments/assets/2a7d3adf-7da2-4fb2-8d01-55c4f1a0460a" />

### 4. If you want to install Fork3X as a plugin

To install the plugin, right click the tools you just inserted, then navigate to Save/Export → Save as Local Plugin. Simply press Save and the plugin should now be installed.

<img width="312" height="329" alt="Plugin" src="https://github.com/user-attachments/assets/2fdae558-1112-4439-88c2-7ce454fd2a06" />

On Windows (this doesn't work on Linux as Vinegar is a flatpak file), the same can be accomplished by inserting the .rbxm file into %localappdata%\Roblox\Plugins.

## On Roblox (in-game):

### 1. Open the test place

Fork3X's test place is open-source as well to allow people who are unfamiliar with GitHub to have Fork3X.

You can open it in Studio by pressing the three dots next to the game's title, then Edit in Studio.

<img width="318" height="84" alt="Place" src="https://github.com/user-attachments/assets/ab80e546-1950-46c4-be12-5764407fc638" />

### 2. Find the right version

The best version is always the one you see at the bottom when opening the place. To get the tools, go in ServerStorage → Versions, and find the version you want.

<img width="386" height="161" alt="ServerStorage" src="https://github.com/user-attachments/assets/c8236841-9a84-4486-9560-0a78a78e9c08" />

### 3. Copy it and insert it in your game

By right clicking on the tools you want and pressing "Copy" or pressing Ctrl+C (Cmd+C on Mac), you can insert the tools in your game by right clicking, then pressing "Paste" where you want the tools to be, or pressing Ctrl+V (Cmd+V on Mac).

# Setting up Fork3X

## If you're making a new game / have a game without having edited F3X

When making a new game from scratch or replacing the original Building Tools, there is no problem in simply using Fork3X out of the box. However, Fork3X has a great bunch of settings you can change in order to make your game/experience safer, more comfortable, and easier to manage.

### Finding the Options module

All the forementioned settings can be found in a ModuleScript named Options. It can be found inside the tools.

<img width="352" height="105" alt="OptionsModule" src="https://github.com/user-attachments/assets/a3bccc29-b1ed-46ad-8853-b1ffbc2724f0" />

### Navigate the Options

Every option can be found in [this slowly expanding wiki page](https://github.com/VikkoMakesStuff/Fork3X/wiki/Options). Here are a few options you might probably want to adjust:

* **All the options inside Security:** they're all documented in the page above, and in most cases don't require scripting experience to change. Acknowledge the following:

> - **GetScope is an extremely useful function if you don't want people to be able to manipulate the Workspace.** You can create a folder inside Workspace, give it a familiar name, then set this as the GetScope function:
> ```luau
> GetScope = function(Player)
>	return workspace.NAMEOFTHEFOLDER -- Replace NAMEOFTHEFOLDER with your folder's name
> end,
> ```
> This will make people unable to select, delete, or change objects out of this folder. Another workaround is to place what you don't want people to >select inside Terrain.
> - **If you have a Discord server and want to be aware when triggering securities,** Fork3X allows you to send messages to a server's webhook. With the default moderation functions, you can put your webhook's link inside Libraries -> CommunicationBridge -> Setup instead of `local Webhook = nil`.
- **Review some of the settings inside Permissions.** These are extremely simple to edit and can easily counter typical issues. Here's a list of settings you might want to edit:
> - CloningDelay: A delay of 1 second is recommended to make unanchored parts spamming slower and allow a quicker reaction against those behaviours.
> - CanUseExplorer: In case the Explorer is a problem for you, you can disable it here by setting this setting to `false`. Remember! If you disable the explorer because you don't want people to use the explorer to delete things they didn't build, use the GetScope trick given at the beginning!
> - CanExport: If you don't want people to export things from your game, you can disable it there. If you only want to restrict what they can export, you can always edit SavingLoading → PreSerialization to only allow things from your own game to be exported (this also applies to Saving/Loading sadly).
> - InstanceBlacklist: Remember to blacklist Instances you deem unsafe. It's recommended to add "Spawn" in this list because those objects are easily disruptive.
> - ToolsBlacklist: You can put any tool you don't want here.
> - ConstraintsBlacklist: If you experience issues with constraints (welds, ropes, rods, etc...), remember to always put their class name (`"RopeConstraint"` for instance) inside this list to disable them.
- **Feel free to also raise the value of SavingLoading -> LoadDelay.** 30 is a good value, meaning that people can only load a single build every 30 seconds, which prevents Saving/Loading to be used to spam parts.

Feel free to have a look at the other options if you want (although you may not understand them). If you have programming experience, you may definitely want to check both `CheckPermission` and `SetPermission` options inside Permissions to set up an ownership system, and also change the settings in Consequences to take action when someone triggers securities.

## If you want to update a game with a modified build of F3X

Although it may seem discouraging to have to port a mod's code to Fork3X, many things can be easily future-proofed thanks to the Options module. Do note your Options module is forward-compatible, and so can just be used instead of the default Options module when updating.

Feel free to check the documentation above and [the Options wiki](https://github.com/VikkoMakesStuff/Fork3X/wiki/Options) to apply some changes you made directly inside F3X's code so you don't need to erase main parts of Fork3X's code.

Here are some more yet extremely useful options to port your current system to Fork3X:

- **The modifications category:** every option in this category allows you to directly change Fork3X's code from the Options module, while keeping updating simple and stupid. Here's an overview of those options:
> - **CustomCoreFunctions:** You can add and change functions inside the Core module here, and also add keybinds without headache. You must build the function like this (replace `NAMEOFTHEFUNCTION`, `YOURFUNCTION` and `KEYBIND`):
> ```luau
> NAMEOFTHEFUNCTION = { YOURFUNCTION, KEYBIND }
>```
> Also note the following:
> > - When fired, the first argument will **always** be the Core module. Remember to put it as the first argument. HOWEVER, you can fire your function as you would normally (if you had one argument for the function, you'd send one argument as well when firing it)
> > - `KEYBIND` can be a string with the name of your key with Enum.Keycode, a table with strings inside if you want to add multiple keybinds, or nil if you don't want keybinds.
> - **CustomCoreConnections:** This allows you to run code to directly manipulate the Core module. It can accomplish the same as CustomCoreFunctions, but the latter is more intuitive than the former. As the name indicates, it's mostly useful if you want to connect events to what happens in the Core module.
> - **ExtraSyncAPIFunctions:** If you added extra tools or added stuff inside SyncModule.Actions, you can add it here as well. Just like CustomCoreFunctions, the two first arguments are always the Player and the Security module. However, the SyncModule will get a new architecture in v3.2.2, which will allow better access to the SyncModule, so feel free to replace directly the functions inside the SyncModule in the meantime.
- If you added custom tools, make sure to have transferred the SyncModule function as forementioned and also to have added your tools to the Loader module. At the moment, extra tools cannot be added via the Options module, so you'll have to do this each time there's an update. This will however change in v3.2.3.
> [!TIP]
> Are you icons too big? Three new parameters got added to the Core.AddToolButton function! They're respectively the icon's size, position, and AnchorPoint! Feel free to adjust them to make your icons more consistent.
- You can ask for help: If you're running into issues when porting, the creator of Fork3X is always available to help. Feel free to hit them up if you need an answer to a question or if you encounter a roadblock when porting.

# Updating Fork3X

As time passes, Fork3X gets updates that introduce new features, patches, and also security fixes.

This is why it's always important to have the latest version of Fork3X to keep your game safe from DDoS attacks (older versions before v3.2.0 have very dangerous flaws, so if you read this and have an older version, it's time to update).

Starting from v3.2.0.5, you'll get notified whenever a new version releases. Starting from v3.2.0.8, you can also see what's new inside the update to see if it's worth updating.

## Installing a newer version of Fork3X

Follow the instructions [here](https://github.com/VikkoMakesStuff/Fork3X/wiki/Installing-and-Maintaining-Fork3X#getting-Fork3X) to install the latest version of Fork3X, and insert the tools inside your game.

### With the tools

If you edited the Options module, just delete the Options module inside the new tools you just inserted, and drop your older Options module inside instead. Every change you made inside this module will remain after updating.

### With the plugin

The plugin doesn't depend on the Options module. You can just do the same as you did [here](https://github.com/VikkoMakesStuff/Fork3X/wiki/Installing-and-Maintaining-Fork3X#4-if-you-want-to-install-Fork3X-as-a-plugin) while making sure you replace the file you saved previously.
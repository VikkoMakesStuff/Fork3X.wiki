In order to ensure maximum comfort in-game, Fork3X can use services to do the following:

- Find a MeshPart's mesh and texture ID by inserting the asset
- Make a mesh accurately fit the part
- Search MeshParts with the Marketplace tool
- Save objects to load them later

Those features can be very helpful for users, and don't require them to open their browser to find such assets.

Roblox sadly doesn't let Fork3X do this in a first time. This tutorial attempts to explain how to make most of those services function.

## (Easy) Enable the required settings to make most things work

If you don't know what's an API, don't worry because this first part doesn't require us to dive into nerdy stuff for now. 🤓

In order to enable Saving/Loading, mesh extraction, and mesh sizing, it's as simple as:

1. Heading to File -> Game Settings (Make sure you published your game!)
2. Click on the Security tab (at the left of the window, you have a lot of buttons with names like "Basic Info", "Security", ...)
3. Enable the following:
	* Enable Studio Access to API Services: it's all about if the game can ask stuff to servers. We need this to ask Roblox to save our builds 						and also for searching meshes later.
	* Allow Loading Third Party Assets: in order to know how big a mesh is, we need to insert it. Fork3X will NEVER insert models or scripts: everything is sandboxed, and Fork3X will return an error when submitting a model.

This will allow us to unlock most features, such as mesh extraction/sizing and saving/loading.

## (Advanced) Allow Fork3X to search meshes 🌐

This is something tough that will require us more steps. 🤓

You can't execute some code alone to search meshes. You will need to ask a server that's allowed to do it to give you information.

This is why we must tell Fork3X whether it can search meshes to prevent errors. We will also need a **Secret** in order to tell Roblox servers we're legitimate.

### Setting up the API key

Roblox's documentation doesn't explain very well how to set this up. This tutorial will attempt to make this clearer for most people.


1. Open Roblox on your browser, and click on "Create" at the top.
2. Before setting up your secret, we must know WHERE to set it up.
	* At the very best, we need to set this up on a player's profile. This is better [as explained here](https://devforum.roblox.com/t/deferred-api-key-consolidation-deprecating-group-owned-api-keys/4068530/57), even when setting this up for a group.
	* In extreme cases, you can set up the API key on your group. Be aware that this is unrecommended by Roblox.
3. Once you decided where you want to set up your key, click the dropdown under under the Roblox Creator title (top left), and choose your account/group.
4. Click on "All Tools" (last option in the sidebar), and click on "API keys"
5. It's time to create our API key! Press "Create API key", and complete the following options:
	* Name: you just need to give a name that helps you to recognise your key
	* Access Permissions: we just need to add creator-store-products as an API system, and read as an operation (dropdown under the title)
6. Click on Save & Generate Key. Once done, a bunch of text will appear above the button. Copy it, and save it somewhere safe.

We have now created our API key that's ready to be used in-game. Note that if there are no requests for 60 days, your key will automatically expire.

### Setting up the secret

To prevent malicious actors, Roblox asks us a secret to confirm the request comes from a game on Roblox, and not anyone else that could apply unwanted changes.

A secret is like a key to open a door (the server to which we want to ask *"Can I have a list of MeshParts, please?"*). You cannot use any key to open that door, and the one "shape" of the key is actually the text we saved before. 🔑

In order to set up your secret, you need to do the following:

1. Find the game on which you want to use Fork3X, click on it, and head to the Secrets tab (at the side of your window, there should be a Secrets button in the Configure option)
2. Press on "Create Secret" and set the following:
	* Name: Find a name that can easily be remembered (it can be different from the API key's). You'll need it afterwards.
	* Secret: the "Shape" of the key that was mentioned before. This means that you must enter the text you have saved earlier here.
	* Domain: the "Door" that we're going to open with the key, so "*roblox.com" (remove the quotes of course)
3. Once we're done with changing the settings, just press "Create".

### (OPTIONAL) Setting up the secret for in-studio testing

If you want to test the API key in Roblox Studio, we need a few extra steps:

1. Open your game in Roblox Studio, and head back to File -> Game Settings
2. Go back in the "Security" tab. Press the "Create" button under "Local Secrets".
3. A secret named (new secret <number>) will appear. Click on the three dots and press "Edit".
4. Set the key's settings to the following:
	* Name: Put back your previous secret's name
	* Domain: "*roblox.com" (remove the quotes of course)
	* Leave the last setting empty: it's already the same as our previous secret's!
5. Press on the Save button at the bottom and your key should work in Roblox Studio!

<details>
<summary>And what about the plugin? Can I set this up too?</summary>
This currently isn't possible. However, with the arrival of plugin settings in v3.2.1, this will probably be possible! Stay tuned!
</details>

### Wrap the whole tutorial up - Setting up Fork3X to send requests to the API key

The last step is probably the easiest one. Fork3X won't send requests by default, so we'll have to tell it that he can.

1. Find the building tools and open the Options script/module by double clicking on it.
2. Change the following options to the value:
	* `EnableAPIs = true;`
	* `SearchingSecret = "[YOUR SECRET'S NAME]";` (change [YOUR SECRET'S NAME] with your secret's name obviously)
3. Click on Play at the top and see if it works (go in Marketplace Tool and verify you have two options and that something displays)! If it doesn't, please share the error in the GitHub's Issues or in the DevForum post [here](https://devforum.roblox.com/t/fork3x-a-solo-driven-and-open-source-f3x-btools-mod-v320/3622698/82).

## Conclusion

If everything has worked correctly, you can now use every Fork3X features without any issue. This should enhance most player's experience and make Fork3X more comfortable!
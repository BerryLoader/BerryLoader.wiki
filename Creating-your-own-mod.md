To create your own mod, you can use our [Mod Template](https://github.com/BerryLoader/mod-template), which is what this section of the Wiki will cover.

# Step 1: Use or clone the template

You can either create your own repository by clicking the `Use this template` button, or clone the repository and start developing right away. (NOTE: If you use the second method and want to create a repository later on, you have to set a different remote url for your repository)

# Step 2: Configure your files

There are 2 files you need to set up before compiling your mod: 
* `YourMod.csproj`, which tells the compiler about your mod

![image](https://user-images.githubusercontent.com/33525058/183460956-853fa94d-2eb5-42c0-bc1b-938dbddab8e2.png)

* `YourMod.csproj.user`, which tells the compiler where to look for game libraries (**IMPORTANT:** Add this file to your `.gitignore` after renaming and editing it)

![image](https://user-images.githubusercontent.com/33525058/183461027-6ab8c0bc-6c40-42f7-b21d-daf841c0cc49.png)

Change all instances of "YourMod" to your mod's ID.

# Step 3: Start developing

Check out the [guide for creating your first card](https://github.com/BerryLoader/BerryLoader/wiki/Creating-your-first-card), or any of your favorite mods!

# Step 4: Test and distribute your mod

You can use our [build script](https://github.com/BerryLoader/scripts/blob/main/build.py) to easily compile your mod, copy over the necessary files, and launch the game. For more information, check out the [BerryLoader/scripts](https://github.com/BerryLoader/scripts) repository.

You are encouraged to distribute your mod on [Thunderstore](https://stacklands.thunderstore.io), check out their [documentation](https://stacklands.thunderstore.io/package/create/docs/) for more info.

# Pro tips

- Read the source code of Stacklands, a guide for decompiling the game can be found [here](https://github.com/BerryLoader/BerryLoader/wiki/Decompiling-Stacklands)
- Install [UnityExplorer](https://github.com/sinai-dev/UnityExplorer) to have a better look at what's happening inside the game
- Install [DebugCheats](https://stacklands.thunderstore.io/package/benediktwerner/DebugCheats/) to access a bunch of cheats which make testing your mod way easier

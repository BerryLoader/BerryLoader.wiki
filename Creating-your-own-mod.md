To create your own mod, you can use our [Mod Template](https://github.com/BerryLoader/mod-template), which is what this section of the Wiki will cover.

# Step 1: Use or clone the template

You can either create your own repository by clicking the `Use this template` button, or clone the repository and start developing right away. (NOTE: If you use the second method and want to create a repository later on, you have to set a different remote url for your repository)

# Step 2: Configure your files

There are 2 files you need to set up before compiling your mod: 
* `YourMod.csproj`, which tells the compiler about your mod
* `YourMod.csproj.user`, which tells the compiler where to look for game libraries (**IMPORTANT:** Add this file to your `.gitignore` after renaming and editing it)

Change all instances of "YourMod" to your mod's ID.

# Step 3: Start developing

Check out the [example mod](https://github.com/BerryLoader/example-mod) for some examples, or any of your favorite mods!

# Step 4: Test and distribute your mod

You can use our [build script](https://github.com/BerryLoader/scripts/blob/main/build.py) to easily compile your mod, copy over the necessary files, and launch the game. For more information, check out the [BerryLoader/scripts](https://github.com/BerryLoader/scripts) repository.

You are encouraged to distribute your mod on [Thunderstore](https://stacklands.thunderstore.io), check out their [documentation](https://stacklands.thunderstore.io/package/create/docs/) for more info.

# Pro tips

- Enable the [BepInEx console](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/1_setup.html#installing-and-configuring-bepinex) to see log outputs in real time (skip the installation guide on the website, BepInEx is installed alongside BerryLoader)
- Read the source code of Stacklands, a guide for decompiling the game can be found [here](https://github.com/BerryLoader/BerryLoader/wiki/Decompiling-Stacklands)
- Install [UnityExplorer](https://github.com/sinai-dev/UnityExplorer) to have a better look at what's happening inside the game

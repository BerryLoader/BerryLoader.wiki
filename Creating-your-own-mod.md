To create your own mod, you can use our [Mod Template](https://github.com/BerryLoader/mod-template), which is what this section of the Wiki will cover.

# Step 1: Use or clone the template

You can either create your own repository by clicking the `Use this template` button, or clone the repository and start developing right away. (NOTE: If you use the second method and want to create a repository later on, you have to set a different remote url for your repository)

# Step 2: Configure your files

There are 2 files you need to set up before compiling your mod: 
* `manifest.json`, which tells BerryLoader about your mod
* `YourMod.csproj`, which tells the compiler about your mod 

Change all instances of "YourMod" to your mod's ID.

# Step 3: Set up the libraries

To compile your mod, it will need 2 libraries:
* `Assembly-CSharp.dll` from `Stacklands/Stacklands_Data/Managed`
* `BerryLoader.dll` from `Stacklands/BepInEx/plugins/BerryLoader`

You can configure the location of these in your `YourMod.csproj` file, or drag them in your mod's folder.

# Step 4: Start developing

Check out the [example mod](https://github.com/BerryLoader/example-mod) for some examples, or any of your favorite mods!

# Step 5: Test and distribute your mod

After compiling your mod, by default the built DLL will be in `bin/Debug/netstandard2.0`. Copy the DLL, your `manifest.json`, and all other necessary folders into `mods/<YourModsID>`. Your mod's id, your mod's DLL, and the folder __all must have the same name__. EXAMPLE: 

![image](https://user-images.githubusercontent.com/33525058/174448735-091ae688-c081-43a3-b7b4-a0de12a0a121.png)

## Pro tips:

- Read the source code of Stacklands, a guide for decompiling the game can be found [here](https://github.com/BerryLoader/BerryLoader/wiki/Decompiling-Stacklands)
- Install the [Runtime Unity Editor](https://github.com/ManlyMarco/RuntimeUnityEditor) to have a better look at what's happening inside the game
- Enable the [BepInEx console](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/1_setup.html#installing-and-configuring-bepinex) to see log outputs in real time (skip the installation guide on the website, BepInEx is installed alongside BerryLoader)

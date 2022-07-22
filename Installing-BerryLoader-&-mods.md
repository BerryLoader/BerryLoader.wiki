This portion of the Wiki will focus on installing BerryLoader and mods.

# RECOMMENDED: Backup Stacklands
It is recommended to make a backup of your Stacklands directory, and only install BerryLoader and mods there.

# DISCLAIMER:
Stacklands isn't supported in the Thunderstore Mod Manager yet. The current estimate is early august. Since this process is handled by Thunderstore developers, there is sadly nothing we can do to speed up the process.

# Step 1: Install BepInEx
Install the [pre-configured BepInEx pack](https://stacklands.thunderstore.io/package/BepInEx/BepInExPack_Stacklands) from Thunderstore. The final Stacklands folder should look like this:

![image](https://user-images.githubusercontent.com/33525058/180483489-8e2d537e-34b5-4283-88a5-51f487e77da9.png)

# Step 2: Install BerryLoader

You can find [BerryLoader on Thunderstore](https://stacklands.thunderstore.io/package/BerryLoader/BerryLoader), or download it from [GitHub Releases](https://github.com/BerryLoader/BerryLoader/releases). Extract it into `BepInEx/plugins/BerryLoader`. The final folder should look like this:

```
plugins/
  BerryLoader/
    BerryLoader.dll
    discord_game_sdk.dll
    icon.png
    manifest.json
    README.md
```

# Step 3: Install mods

You can install any other mod from [Thunderstore](https://stacklands.thunderstore.io/) by extracting it into `BepInEx/plugins/<mod name>`.

## Wrapping Up
That should be it! You can now run Stacklands.

After launching the game, the main menu should have a few changes:

* The title now includes BerryLoader

![image](https://user-images.githubusercontent.com/102437721/174092615-ac662aac-b52c-4e5d-983b-3318cd6f21fd.png)

* A Mod Options menu, which contains settings for BerryLoader and installed mods (soon!).

![image](https://user-images.githubusercontent.com/102437721/174092693-e3417f02-b408-42e7-ade5-5e0773fa4260.png)

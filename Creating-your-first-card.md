This section of the wiki will guide you through creating your first custom card with BerryLoader. This guide assumes that you already set up the [mod template](https://github.com/BerryLoader/BerryLoader/wiki/Creating-your-own-mod).

# Step 1: Create the JSON file

BerryLoader loads custom cards from JSON files. These files must be next to your mod's DLL in a folder named `Cards`:

![image](https://cdn.discordapp.com/attachments/1000188860577349642/1006205494194610196/unknown.png)

The mod template includes a `placeholder.json`, feel free to delete or rename this file. The name of the file should be your card's name.

The card JSON file holds some basic information about your card, such as the name, description, icon, etc. Example:

```json
{
	"id": "yourmod_coal",
	"nameOverride": "Coal",
	"descriptionOverride": "A black rock",
	"value": 3,
	"type": "resources",
	"icon": "coal.png",
	"script": "YourModNS.Coal"
}
```
- `id` is the card's ID, this should be prefixed with your mod's ID to avoid ambiguity
- `nameOverride` and `descriptionOverride` set the card's name and description with BerryLoader's ModOverride system (docs soon). While this is a quick way to make a card, you should use the [Localization system](https://github.com/BerryLoader/BerryLoader/wiki/Localization) and configure the terms with `nameTerm` and `descriptionTerm`
- `value` is the card's cost, set this to `-1` if you want the card to be unsellable
- `type` is the type of the card and must be a value from the `CardType` enum found in the code of Stacklands
- `icon` is the name of a file in the `Images` folder, which should also be next to your mod's DLL
- `script` is the name of a class you want to be assigned to the card, which must extend `CardData` (this value is optional)

For more info, check the [JSON files guide](https://github.com/BerryLoader/BerryLoader/wiki/JSON-files#cards).

# Step 2: Scripting

Create a new C# file that will hold your class(es). For this guide, create `Source/Coal.cs`. Create a new class in this file which extends `CardData`:

```cs
namespace YourModNS
{
	public class Coal : CardData
	{
		protected override void Awake()
		{
			base.Awake();
			Plugin.L.LogInfo("coal spawned!");
		}

		public override void Clicked()
		{
			base.Clicked();
			Plugin.L.LogInfo("coal clicked!");
		}
	}
}
```

If you recompile your mod and launch the game, you will now see your new card appear in the debug menu (<kbd>K+O+F1</kbd>, or <kbd>F1</kbd> if you are using [DebugCheats](https://stacklands.thunderstore.io/package/benediktwerner/DebugCheats/)):

![image](https://user-images.githubusercontent.com/33525058/183450492-2186e8cb-1177-4111-8125-1b92fd0bd176.png)

You should now get logs when the card spawns and when it's clicked:

![image](https://user-images.githubusercontent.com/33525058/183450593-65a3e37e-e9a0-4b79-9ed4-8c7bee0682fb.png)

# Step 3: Learning more

Stacklands includes many card scripts, some noteworthy classes are `Combatable`, `Mob`, `Enemy`, `Animal`, `Food`, `Harvestable`, `Chest`, and `Villager`. You can extend all of these to change their functionality for your own cards.
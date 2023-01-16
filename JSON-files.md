BerryLoader supports loading data from JSON files, which is what this section of the Wiki will cover.

# Cards
Example: 
```json
{
	"id": "yourmod_examplecard",
	"nameOverride": "Example card",
	"descriptionOverride": "Example description",
	"nameTerm": "yourmod_examplecard_name",
	"descriptionTerm": "yourmod_examplecard_description",
	"value": 3,
	"type": "resources",
	"icon": "icon.png",
	"audio": "bruh.mp3",
	"script": "YourModNS.ExampleCardData"
}
```
- `id` is the unique ID of your card. You should prefix this with your mod's ID to avoid conflicts with other mods.
- `nameOverride` and `descriptionOverride` set the card's name and description with BerryLoader's [ModOverride system](https://github.com/BerryLoader/BerryLoader/wiki/ModOverrides). While this is a quick way to make a card, you should use the [Localization system](https://github.com/BerryLoader/BerryLoader/wiki/Localization) and configure the terms with `nameTerm` and `descriptionTerm`
- `value` is the value of the card
- `type` is any value from the `CardType` enum found in the Stacklands source code
- `icon` is one of the files found in your `Images` folder. Format must be PNG and resolution should be 1024x1024.
- `audio` is one of the files found in your `Sounds` folder. Format must be MP3. Optional.
- `cardDataScript` is one of your classes which extends `CardData`. Must be prefixed with namespace. Optional.


# Booster packs
Example:
```json
{
	"id": "yourmod_examplebooster",
	"nameOverride": "Example Pack",
	"nameTerm": "yourmod_examplepack"
	"minAchievementCount": 3,
	"cost": 1,
	"icon": "icon.png",
	"cardBags": [
		{
			"type": "Chances",
			"cards": 3,
			"setCardBag": "",
			"chances": [
				{
					"id": "yourmod_examplecard",
					"chance": 1,
					"hasMaxCount": false,
					"maxCountToGive": 0,
					"Prerequisite": ""
				}
			]
		}
	]
}
```

NOTE: While custom booster packs are implemented in BerryLoader, they haven't been fully researched yet. Use the `Dump Boosterpacks` feature to learn more about how the vanilla packs are made.

# Blueprints
Example:
```json
{
	"id": "blueprint_yourmod_stuff",
	"nameOverride": "Idea: Stuff",
	"nameTerm": "blueprint_yourmod_stuff_name",
	"group": "Resources",
	"icon": "icon.png",
	"hideFromIdeasTab": false,
	"hideFromCardopedia": false,
	"isInvention": false,
	"needsExactMatch": true,
	"subprints": [
		{
			"requiredCards": "yourmod_examplecard, berry",
			"cardsToRemove": "berry",
			"resultCard": "soil",
			"extraResultCards": "",
			"time": 10,
			"status": "Making stuff"
		}
	]
}
```

- `id` is the unique ID of your blueprint. You should prefix this with your mod's ID to avoid conflicts with other mods.
- `nameOverride` sets the card's name with BerryLoader's [ModOverride system](https://github.com/BerryLoader/BerryLoader/wiki/ModOverrides). While this is a quick way to make a card, you should use the [Localization system](https://github.com/BerryLoader/BerryLoader/wiki/Localization) and configure the term with `nameTerm`
- `group` is any value from the `BlueprintGroup` enum found in the Stacklands source code
- `icon` is one of the files found in your `Images` folder. Format must be PNG and resolution should be 1024x1024.
- `hideFromIdeasTab` is a boolean that will hide your idea from the ideas tab if set to `true` (`false` by default)
- `hideFromCardopedia` is a boolean that will hide your idea from the cardopedia tab if set to `true` (`false` by default)
- `isInvention` is a boolean that will make the card uncraftable until the blueprint is discovered if set to `true` (`false` by default)
- `needsExactMatch` is a boolean that will require a stack of cards to match the blueprint exactly if set to `true` (`true` by default)
- `subprints` is an array of subprints
  - `requiredCards` is a list of card IDs which are required for the subprint, seperated by a comma
  - `cardsToRemove` is a list of card IDs which will be removed when the action is complete, seperated by a comma
  - `resultCard` is a card ID which will be spawned when the blueprint is complete
  - `extraResultCards` is a list of card IDs which will be spawned when the action is complete, seperated by a comma
  - `time` is a float which determines how long it will take for the blueprint to finish
  - `status` is the string that will appear in the bottom left info box when you hover on the subprint in progress
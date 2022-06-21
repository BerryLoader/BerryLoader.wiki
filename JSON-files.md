BerryLoader supports loading data from JSON files, which is what this section of the Wiki will cover.

# Cards
Example: 
```json
{
	"id": "yourmod_exampleid",
	"name": "An awesome card",
	"description": "This card is so amazing",
	"value": 3,
	"type": "resources",
	"icon": "icon.png",
	"audio": "bruh.mp3",
	"cardDataScript": "YourModNS.ExampleCardData",
	"gameCardScript": "YourModNS.ExampleGameCard"
}
```
- `id` is the unique ID of your card. You should prefix this with your mod's ID to avoid conflicts with other mods.
- `type` is any value from the `CardType` enum found in the Stacklands source code
- `icon` is one of the files found in your `Images` folder. Format must be PNG and resolution must be 1024x1024.
- `audio` is one of the files found in your `Sounds` folder. Format must be MP3. Optional.
- `cardDataScript` is one of your classes which extends `CardData`. Must be prefixed with namespace. Optional.
- `gameCardScript` is one of your classes which extends `GameCard`. Must be prefixed with namespace. Optional.
Stacklands has a built-in localization system in the form of the `SokLoc` class (the source code of which can be found in `SokLoc.dll`). BerryLoader provides the `LocAPI` class which lets you easily load your own strings into the localization system.

# Creating your localization document

The `LocAPI` lets you load strings from a local file or Google Sheets. 

The first row of the localization document should look like this:
```
Term | Notes | English | Dutch | ...
```
Each language should have it's own column. YOU DO NOT NEED TO MAKE COLUMNS FOR LANGUAGES YOU DON'T PROVIDE TRANSLATIONS FOR, `LocAPI` will ignore those columns and will always fall back on the English translation.

Make sure your terms are unique, prefixing them with your mod's ID is an easy way to ensure this.

![image](https://user-images.githubusercontent.com/33525058/182152402-2bab35bc-d1b4-4dee-91a9-57b84bc0b99c.png)

# Loading your localization document into the game

`LocAPI` provides 2 methods for loading your document: `LoadTsvFromFile` and `LoadTsvFromGoogleSheets`. 

Example:
```cs
LocAPI.LoadTsvFromFile("D:\localization.txt");
LocAPI.LoadTsvFromGoogleSheets("https://docs.google.com/spreadsheets/d/1JEgTEobPBjhD8Yv0wUZN_Jf4f4ERyZ3zczCt3e58loU/export?format=tsv");
```

# Using SokLoc

To get a translated string, use the `SokLoc.Translate` method.

```cs
SokLoc.Translate("yourmod_test"); // "very epic string"
SokLoc.instance.SetLanguage("Dutch"); // YOU SHOULDN'T CALL THIS METHOD DIRECTLY, it gets called when the player changes the language in the settings menu
SokLoc.Translate("yourmod_test"); // "zeer epische text"
```

# Using LocParams

The localization system provides an easy way for handling variables within strings. By surrounding text with `[]`, it's handled as a variable. Example: `wow, an [epic_param]!`.

```cs
SokLoc.Translate("yourmod_param_test", LocParam.Create("epic_param", "apple")); // "wow, an apple!"
// wow, an [param1] and an [param2]!
SokLoc.Translate("yourmod_params_test", LocParam.Create("param1", "apple"), LocParam.Create("param2", "orange")); // "wow, an apple and an orange!"
```

# Using plurals

The localization system provides an easy way for handling cases where a string should be translated differently based on a variable number. You can seperate the singular and plural forms by prefixing them with `<one>` and `<other>`. Example: `<one>give me one more coin<other>give me [count] more coins`.

```cs
SokLoc.Translate("yourmod_plural_test", LocParam.Plural("count", 1)); // "give me one more coin"
SokLoc.Translate("yourmod_plural_test", LocParam.Plural("count", 3)); // "give me 3 more coins"
```

# Exporting your document in TSV format

## Excel

`File > Save As` and select `Tab Separated Value (.txt)` as the format. **NOTE:** Excel may add an empty line to the end of the file, which can cause BerryLoader to parse it improperly. If this is the case, simply remove the last empty line in the file.

## Google Sheets

`File > Share > Publish to web` and select `Tab-seperated values (.tsv)` as the format.

![image](https://user-images.githubusercontent.com/33525058/182158535-63ec937e-7b69-4f34-b503-5cf8cb86f9d9.png)
 
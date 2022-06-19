If your mod implements classes which extend `BerryLoaderMod`, they get access to a few methods which are called at different points during the custom data injection process: 
* `Init`
* `PreInjection` 
* `PostInjection`

Example:
```cs
class Main : BerryLoaderMod
{
  public override void Init()
  {
    BerryLoader.L.LogInfo($"Hello from the example Init method!");
  }
}
```

## Hook order

* All mods are loaded (order determined by dependencies in the manifest files)
* `Init()` methods are called on all classes which extend `BerryLoaderMod`. This function **only runs once**
* `PreInjection()` methods are called on all classes which extend `BerryLoaderMod`. This function runs **every time `WorldManager.Awake` is called**
* Cards, blueprints, and boosterpacks are loaded from json files
* `PostInjection()` methods are called on all classes which extend `BerryLoaderMod`. This function runs **every time `WorldManager.Awake` is called**

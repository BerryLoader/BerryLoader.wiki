BerryLoader provides a `ModOverride` system, which lets you easily override the name or description of a card. BerryLoader automatically adds a `ModOverride` component to custom cards. If you want to use this on a vanilla card, you will have to manually add the component to the card. While this system supports description, it already exists in Stacklands (`CardData.descriptionOverride`), in most cases you should use that instead.

# Using ModOverride

```cs
class Example : CardData
{
	protected override void Awake()
	{
		base.Awake();
		this.GetComponent<ModOverride>().Name = "name override!";
	}
}
```


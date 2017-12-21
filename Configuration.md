# Default Configuration

```csharp
CompareLogic logic = new CompareLogic();
logic.Config.MaxDifferences = 100;
```

# Pass in the Configuration
```csharp
ComparisonConfig config = new ComparisonConfig();
config.MaxDifferences = 100;
CompareLogic logic = new CompareLogic(config);
```

# Save and Load the Configuration as JSON
_Example_

```csharp
[Test]
public void LoadConfigurationTest()
{
	//Arrange
	CompareLogic compareLogic = new CompareLogic();
	string filePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "config.json");

	compareLogic.Config.CaseSensitive = false;
	compareLogic.SaveConfiguration(filePath);

	//Act
	compareLogic.Config = new ComparisonConfig(); //Wipe out the current config
	compareLogic.LoadConfiguration(filePath);

	//Assert
	Assert.IsFalse(compareLogic.Config.CaseSensitive);
}
```

# Application Settings Configuration

Edit the resource file for the application settings

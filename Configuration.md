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

# Application Settings Configuration

Edit the resource file for the application settings

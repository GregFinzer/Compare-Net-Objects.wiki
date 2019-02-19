Ignore millisecond differences between DateTime values or DateTimeOffset values.  The default is 0 (any time difference will be shown).

```csharp
//Ignore any millisecond differnces
CompareLogic compare = new CompareLogic();
compare.Config.MaxMillisecondsDateDifference = 999;
```

When comparing DateTimeOffsets, offsets will be compared as well as the UtcDateTimes. The default is false.
```csharp
//Ignore timezones
CompareLogic compare = new CompareLogic();
compare.Config.CompareDateTimeOffsetWithOffsets = true;
```


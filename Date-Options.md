Ignore millisecond differences between DateTime values or DateTimeOffset values.  The default is 0 (any time difference will be shown).

```csharp
CompareLogic compare = new CompareLogic();
compare.Config.MaxMillisecondsDateDifference = 0;
```

When comparing DateTimeOffsets, offsets will be compared as well as the UtcDateTimes. The default is false.
```csharp
CompareLogic compare = new CompareLogic();
compare.Config.CompareDateTimeOffsetWithOffsets = false;
```


When comparing strings or StringBuilder types, perform a case sensitive comparison.  The default is true.

```csharp
CompareLogic compare = new CompareLogic();
compare.Config.CaseSenstive = true;
```

If true, string.empty and null will be treated as equal. The default is false.

```csharp
CompareLogic compare = new CompareLogic();
compare.Config.TreatStringEmptyAndNullTheSame = false;
```
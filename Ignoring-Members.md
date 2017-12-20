Compare .NET Objects has the ability to ignore Properties and Fields of classes in these ways.

_Ignore By the ClassName.MemberName_
```csharp
CompareLogic compare = new CompareLogic();
compare.Config.MembersToIgnore.Add("Person.Name");
```

_Ignore All Members with a Name_
```csharp
CompareLogic compare = new CompareLogic();
compare.Config.MembersToIgnore.Add("UpdateDate");
```

_Ignore with a Wildcard_
```csharp
CompareLogic compare = new CompareLogic();
compare.Config.MembersToIgnore.Add("*Id");
```

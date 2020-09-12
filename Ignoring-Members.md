Compare .NET Objects has the ability to ignore Properties and Fields of classes in these ways.

_Ignore By Expression_
```csharp
CompareLogic compare = new CompareLogic();
compare.Config.IgnoreProperty<Person>(x => x.Name);
```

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

_Ignore with an Attribute_
```csharp
[AttributeUsage(AttributeTargets.Property)]
public sealed class CompareIgnoreAttribute : Attribute
{
}

public class Shipment
{
	public long IdentCode { get; set; }
	public String Customer { get; set; }
	
	[CompareIgnore]
	public DateTime InsertDate { get; set; }
}

CompareLogic compare = new CompareLogic();
compare.Config.AttributesToIgnore.Add(typeof(CompareIgnoreAttribute));
```

_Compare Only Properties with an Attribute_
```csharp
public class Movie 
{
	[Compare]
	public string Name { get; set; }

	public decimal PaymentForTomCruise { get; set; }
}

CompareLogic compare = new CompareLogic();
compare.Config.RequiredAttributesToCompare.Add(typeof(CompareAttribute));
```


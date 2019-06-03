There may be times when you want to access a Blueprint (or C++) class at runtime which wouldn't have normally been accessible from C#. The [UE4 reflection system](https://www.unrealengine.com/en-US/blog/unreal-property-system-reflection) can be used to dynamically access values.

In the following example the short path of a Blueprint class is used to look up the class information, find a int32 property named `TestValue`, and set the value on all actors of that type in the world.

```csharp
[UFunction]
private void OnClick()
{
    UClass unrealClass = UClass.GetClass("SomeBlueprintClass_C");
    if (unrealClass != null)
    {
        UIntProperty intProperty = unrealClass.FindPropertyByName((FName)"TestValue") as UIntProperty;
        if (intProperty != null)
        {
            AActor[] actors = UGameplayStatics.GetAllActorsOfClass(this, unrealClass);
            foreach (AActor actor in actors)
            {
                int currentValue = intProperty.Accessor.GetValue(actor);
                intProperty.Accessor.SetValue(actor, currentValue + 1);
            }
        }
    }
}
```
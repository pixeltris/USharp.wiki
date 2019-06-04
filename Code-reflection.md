There may be times when you want to access a Blueprint (or C++) class at runtime which wouldn't have normally been accessible from C#. The [UE4 reflection system](https://www.unrealengine.com/en-US/blog/unreal-property-system-reflection) makes this possible.

In the following example the short path of a Blueprint class is used to find the class, get a int32 property named `TestValue`, and then set the value on all actors of that class type in the world.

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

It's also possible to dynamically invoke functions using `UObject.DynaimcInvoke` (by passing the function name) or `UFunction.DynamicInvoke`. It should be noted that these kind of function calls are much more expensive than other kinds of function calls.

The following example calls the function `TestFunc` defined in a Blueprint, where there is 1 input of type `Integer` which is passed by reference. The modified value is then printed to the screen.

```csharp
[UFunction]
private void OnClick()
{
    UClass unrealClass = UClass.GetClass("SomeBlueprintClass_C");
    if (unrealClass != null)
    {
        UFunction function = unrealClass.FindFunctionByName((FName)"TestFunc", false);
        if (function != null)
        {
            AActor[] actors = UGameplayStatics.GetAllActorsOfClass(this, unrealClass);
            foreach (AActor actor in actors)
            {
                object[] args = { 0 };
                function.DynamicInvoke(actor, args);
                PrintString("TestFunc: " + args[0], FLinearColor.Red);
            }
        }
    }
}
```
Latent actions can be used to define functions which take an arbitrary amount of time to complete without having to define callback functions in Blueprint (the "Completed" exec pin on the latent function defines the continuation point of execution).

USharp supports 4 versions of latent actions provided by UE4:

- Latent functions (FLatentActionInfo)
- UGameplayTask
- UBlueprintAsyncActionBase
- UOnlineBlueprintCallProxyBase

## Latent functions

✔ Can be static or non-static.  
✔ Can define multiple output execution pins, and are designed in a way that you can invoke the function multiple times until the desired execution path is reached.  
✘ Requires an update function to be defined which is invoked every tick until the action is complete.  

_Note: There is currently a bug which requires latent functions to have an additional parameter (aside from `FLatentActionInfo`). It will crash without an additional parameter. This crash happens with both C++ and C#._

One example of a C++ defined latent function is [UKismetSystemLibrary::Delay](https://api.unrealengine.com/INT/API/Runtime/Engine/Kismet/UKismetSystemLibrary/Delay/index.html) (known simply as [Delay](https://api.unrealengine.com/INT/BlueprintAPI/Utilities/FlowControl/Delay/index.html) to Blueprint). The following is a C# re-implementation of that latent function which has been slightly modified. The delay will have 3 output execution pins and execute 3 times (if the last exec pin is connected to the input to create a loop, this will run forever).

```csharp
class FCustomDelay : FUSharpLatentAction
{
    FLatentActionInfo latent;
    FWeakObjectPtr callbackTarget;

    public float TimeRemaining;
    public ECustomDelayCycle Cycle;

    public FCustomDelay(float duration, FLatentActionInfo latentAction)
    {
        TimeRemaining = duration;
        Cycle = ECustomDelayCycle.First;
        latent = latentAction;
        callbackTarget = new FWeakObjectPtr(latent.CallbackTargetAddress);
    }

    // This is called every tick
    public override void UpdateOperation(FLatentResponse response)
    {
        TimeRemaining -= response.ElapsedTime();
        if (Cycle == ECustomDelayCycle.Final)
        {
            response.FinishAndTriggerIf(TimeRemaining <= 0.0f, latent.ExecutionFunction, latent.Linkage, callbackTarget);
        }
        else if (TimeRemaining <= 0.0f)
        {
            response.TriggerLink(latent.ExecutionFunction, latent.Linkage, callbackTarget);
        }
    }

    // This will be displayed above the node in Blueprint whilst the action is running
    public override string GetDescription()
    {
        return "Delay (" + TimeRemaining.ToString("0.000") + " seconds left)";
    }
}

[UEnum]
enum ECustomDelayCycle : byte
{
   First,
   Second,
   Final
}

[UClass]
class AMyActor : AActor
{
    // Both [Latent] and [LatentInfo] are required.
    // [ExpandEnumAsExecs] allows us to define an enum to specify the output execution pins (otherwise this will default to 1 output pin)
    [UFunction, BlueprintCallable, Latent, LatentInfo("latentInfo"), ExpandEnumAsExecs("cycle")]
    public void MyLatentFunction(float delay, out ECustomDelayCycle cycle, FLatentActionInfo latentInfo)
    {
        FLatentActionManager manager = World.GetLatentActionManager();
        FCustomDelay action = manager.FindExistingAction<FCustomDelay>(latentInfo.CallbackTarget, latentInfo.UUID);
        if (action != null)
        {
            if (action.Cycle != ECustomDelayCycle.Final)
            {
                action.TimeRemaining = delay;
                action.Cycle = (ECustomDelayCycle)(((int)action.Cycle) + 1);
            }
            cycle = action.Cycle;
        }
        else
        {
            manager.AddNewAction(latentInfo.CallbackTarget, latentInfo.UUID, new FCustomDelay(delay, latentInfo));
            cycle = ECustomDelayCycle.First;
        }
    }
}
```
# NOTE: This guide depends on modifications to PluginInstaller.exe which have yet to be made.

# Prerequisites

If you are on MacOS or Linux (or want to run Mono on Windows) you need to grab the latest version of x64 Mono from https://www.mono-project.com/download/stable/

If you want to run .NET Core you need to download the .NET Core _**3.0 preview build**_ from https://github.com/dotnet/core-sdk/blob/master/README.md#installers-and-binaries

# Prebuilt binaries setup

- Download a USharp release build ([windows](https://github.com/pixeltris/USharp/releases/download/UE_4.21/UE_4.21-Windows.x64.zip)) ([mac](https://github.com/pixeltris/USharp/releases/download/UE_4.21/UE_4.21-Mac.zip)) ([linux](https://github.com/pixeltris/USharp/releases/download/UE_4.21/UE_4.21-Linux.zip)) and move the USharp folder from within the zip into your engine plugins folder `/Epic Games/UE_4.21/Engine/Plugins/` _**(it's important that the folder is named "USharp" and the .uplugin file is directly within that folder)**_

- Run `/USharp/Binaries/Managed/PluginInstaller/PluginInstaller.exe` (if you are on Mac / Linux you need to open a terminal in that directory and run `mono PluginInstaller.exe`)

- In PluginInstaller type the `copyruntime all` command. This will copy Mono / .NET Core locally to the USharp folder. _If you are on Linux you also need to use the `buildcpp` command to build the C++ code._

USharp should now be available to enable in the editor (Edit->Plugins->Programming->USharp)

# Generating C# wrapper code

To access native types (AActor, APawn, UActorComponent, etc) you need to generate C# wrapper code

- In the editor open the output log (Window->Developer Tools->Output Log). At the bottom of the output log there should be a text box to enter commands
- Use the `USharpGen modules` command. This will freeze the engine for a short period of time while it generates code
- If the code generates successfully you can then compile it with the command `USharpGen compile`. If it fails to compile navigate to the .sln file it prints out and compile it manually (via msbuild or your favorite C# IDE)

_If the above steps stop working after updating USharp delete the Modules folder at `/USharp/Binaries/Managed/Modules/` and try again._

# Writing C# game code

When you first opened the editor with USharp enabled it should have created a C# project under `/YOUR_PROJECT/Managed/`. Use this to write your C# game code (see the Test.cs file for rough samples of code).

_If your C# project can't resolve UnrealEngine.Runtime.dll / UnrealEngine.dll references:_
- Manually add a reference to `/USharp/Binaries/Managed/Modules/bin/Debug/UnrealEngine.dll` and `/USharp/Binaries/Managed/UnrealEngine.Runtime.dll`
- If it's still broken close the editor then delete `.usharpGenerated` and `USharp.ProjectGeneratedVariables.props` files from your project "Managed" folder. When you next open your project in Unreal Engine the references should be updated
- If it's still broken regenerate the modules using the [USharpGen command](https://github.com/pixeltris/USharp/wiki/Plugin-Setup/#generating-c-wrapper-code)

# Packaging and enabling multiple .NET runtimes

Multiple .NET runtimes can be enabled at the same time (.NET Framework, .NET Core, Mono) and you can switch between them in the editor. This allows for rich debugging between C# / C++ with .NET Core or .NET Framework whilst still being able to use Mono without having to reopen the editor.

`/USharp/Binaries/Managed/DotNetRuntime.txt` is used to determine which runtimes to initialize when USharp first loads. The following are valid entries (one per line, no additional text per line):

- CLR
- CoreCLR
- Mono
- Package:CoreCLR
- Package:Mono

CLR is .NET Framework, CoreCLR is .NET Core and Mono obviously Mono. "Package:" means that the given runtime will be packaged when you are packaging your game (only valid for Mono / CoreCLR).

You can determine which runtimes are enable by typing the `USharpRuntime` command. The same command is also used to switch the active runtime such as `USharpRuntime Mono`.

_NOTE: Packaging will currently copy the runtime folders 2-3 times due to limitations in packaging. An unmodified Mono folder is around 400MB and and .NET Core is around 70MB. These folders can (and should) be trimmed down where appropriate which depends on your requirements. (It will first copy the runtime to `/YOUR_PROJECT/Binaries/`, then possibly a temporary directory used by the packaging process and then finally the target package directory.)_

# Source setup

The setup from source has a couple of additional steps:
- Compile `/USharp/Managed/PluginInstaller/PluginInstaller.sln` and `/USharp/Managed/UnrealEngine.Runtime/UnrealEngine.Runtime.sln`
- Run `/USharp/Binaries/Managed/PluginInstaller/PluginInstaller.exe` (this must be run via `mono` on Mac / Linux) and then type the `buildcpp` command
- Continue the guide from the `copyruntime` step
# Concurrency

The generator is started from multiple different processes when using Unity and Rider:

* /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/**csc.dll**
* /Applications/Rider.app/Contents/lib/ReSharperHost/**JetBrains.Roslyn.Worker.exe**
* /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/**VBCSCompiler.dll**

If we log some information about the working paths to files we get this:

**csc.dll**
```
Directory: /Users/chris.yarbrough/repos/pandority
BaseDirectory: /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/
Exe: /Users/chris.yarbrough/repos/pandority/Packages/com.xarbrough.pandority/SourceGenerator/Pandority.dll
Calling: /Users/chris.yarbrough/repos/pandority/Packages/com.xarbrough.pandority/SourceGenerator/Pandority.dll
Entry: /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/csc.dll
```

**JetBrains.Roslyn.Worker.exe**
```
Directory: /Users/chris.yarbrough/repos/pandority
BaseDirectory: /Applications/Rider.app/Contents/lib/ReSharperHost/
Exe: /var/folders/7c/nz0qtwc940gcthwk_r6427q40000gq/T/JB/AssemblyShadowCopies/cdaf592007284d31946565ebf7152100/6/Pandority.dll
Calling: /var/folders/7c/nz0qtwc940gcthwk_r6427q40000gq/T/JB/AssemblyShadowCopies/cdaf592007284d31946565ebf7152100/6/Pandority.dll
Entry: /Applications/Rider.app/Contents/lib/ReSharperHost/JetBrains.Roslyn.Worker.exe
```

**VBCSCompiler.dll**
```
Directory: /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn
BaseDirectory: /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/
Exe: /var/folders/7c/nz0qtwc940gcthwk_r6427q40000gq/T/VBCSCompiler/AnalyzerAssemblyLoader/c79da44d70c34cbbb439e6d5271495be/1/Pandority.dll
Calling: /var/folders/7c/nz0qtwc940gcthwk_r6427q40000gq/T/VBCSCompiler/AnalyzerAssemblyLoader/c79da44d70c34cbbb439e6d5271495be/1/Pandority.dll
Entry: /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/VBCSCompiler.dll
```

When opening the csproj file in Rider, it also starts its own Roslyn process, which uses the AssemblyShadowCopies directory to store temporary copies of the generator library. This is a feature useful for hot reloading individual assemblies, but not implemented in Unity. The _current directory_ is the same as with Unity, however. The other paths point to the shadow copies of the dlls.

The VBCSCompiler is also started by Unity, but its current directory points to the editor installation and executing assembly is in a temporary folder called AnalyzerAssemblyLoader. None of the paths in this case are useful for user configuration.

When any of the build tools (e.g. MSBuild or Unity's custom system) start building a user project, one or more source generators are instantiated per assembly. For example:
```
Unity
├── A1
│   ├── G1
│   └── G2
└── A2
    ├── G1
    └── G2

Rider
├── A1
│   ├── G1
│   └── G2
└── A2
    ├── G1
    └── G2
```
-> 4 instances of each generator can potentially run at the same time.

**User Configuration**
It would be difficult (and most likely confusing) to use configuration files that are placed relative to the generator DLL.
Configuration is best handled via hooks in the user assembly (e.g. attributes).

**Logging**
Relative file paths to output log messages to disk are confusing for the user because they are scattered across multiple different folders. Absolute file paths work better, however they require concurrency-management techniques to avoid non-atomic write issues.

Logging from source generators turns out to be more difficult than anticipated. Here are some approaches:

1)
A single hardcoded file path that is shared by all generator instances.
- This works ok for crash logs because if one generator throws, most likely the others will to
- However, only the last executing generator will surface its information because it overwrites all the previous ones
- This can be confusing, because if e.g. the generator crashes in Rider (which usually runs faster than Unity), it will show red squiggly lines in the IDE, but Unity might not have the same issue and compile fine. The log is then overwritten by the generator in Unity.

2)
One file per generator type (e.g. EnumHasFlagGenerator) and user assembly.
- It is possible to retrieve information about which assembly is being compiled via `GeneratorExecutionContext.Compilation.AssemblyName`
- This reduces the "collisions" greatly, especially since a single build process (e.g. only Unity) will generally only create one generator per type per assembly.
- Of course this doesn't eliminate the issue, as it's possible to have two build systems running (Rider and Unity) and they can both compile the same assembly at the same time emitting the same generator types.

3)
Rolling file buffers.
- Would solve the issues of information getting lost, assuming the buffer is large enough to host all of the data a developer is interested in within a single session.
- More complex to implement (this would probably be the point where a logging framework makes more sense).
- Might be difficult to read when there is contention. It would be possible to add log tags that indicate the process and thread ids to differentiate messages.

4)
Unique file names (guid or timestamp).
- Avoids information being overwritten.
- Can be confusing for users.
- Fills up the disk space and is difficult to clean, because it is difficult to determine which period of time is the session a developer is interested in.
- In theory, a single shared session file could mark the last write time of any log process. If a new log process starts and the time has advanced far enough, all files are deleted. Of course, in practice, this could also be confusing and lead to accidental log loss.

# EditorConfig File
According to the [Microsoft Docs](https://learn.microsoft.com/en-us/visualstudio/code-quality/use-roslyn-analyzers?view=vs-2022) and the [Source Generators Cookbook](https://github.com/dotnet/roslyn/blob/main/docs/features/source-generators.cookbook.md#access-analyzer-config-properties) it is possible to pass properties from the .editorconfig file into a generator. However, this doesn't seem to be supported in Unity 2021 + JetBrains Rider 2023.

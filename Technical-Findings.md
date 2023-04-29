# Loading user configuration into a source generator

This appears more difficult than originally anticipated, because the generator is started from multiple different processes:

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

Unity runs the source generator inside the Unity project (executing and calling assembly). This is useful because we could place a file next to this assembly and use it for user configuration. Unity starts the process in csc.dll

**However:**
When opening the csproj file in Rider, it also starts its own Roslyn process, which uses the AssemblyShadowCopies directory to store temporary copies of the generator library. This is a feature useful for hot reloading individual assemblies, but not implemented in Unity. The _current directory_ is the same as with Unity, however. The other paths point to the shadow copies of the dlls.

The VBCSCompiler is also started by Unity, but its current directory points to the editor installation and executing assembly is in a temporary folder called AnalyzerAssemblyLoader. None of the paths in this case are useful for user configuration.

**Conclusion**
So it seems the only way to specify a configuration file would be via a well-known path such as the users home directory. This however doesn't make sense for project-specific configuration. A better solution is most likely a custom attribute that needs to be applied to members, classes or assemblies.



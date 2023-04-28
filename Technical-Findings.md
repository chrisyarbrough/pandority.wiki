# Loading user configuration into a source generator

This appears more difficult than originally anticipated, because the generator is started from multiple different processes:

* /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/**csc.dll**
* /Applications/Rider.app/Contents/lib/ReSharperHost/**JetBrains.Roslyn.Worker.exe**
* /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/**VBCSCompiler.dll**

If we log some information about the working paths to files we get this:

[Init_csc.dll.txt](https://github.com/chrisyarbrough/pandority/files/11324801/Init_csc.dll.txt)

[Init_JetBrains.Roslyn.Worker.exe.txt](https://github.com/chrisyarbrough/pandority/files/11324802/Init_JetBrains.Roslyn.Worker.exe.txt)

[Init_VBCSCompiler.dll.txt](https://github.com/chrisyarbrough/pandority/files/11324803/Init_VBCSCompiler.dll.txt)


Unity runs the source generator inside the Unity project (executing and calling assembly). This is useful because we could place a file next to this assembly and use it for user configuration. Unity starts the process in csc.dll

**However:**
When opening the csproj file in Rider, it also starts its own Roslyn process, which uses the AssemblyShadowCopies directory to store temporary copies of the generator library. This is a feature useful for hot reloading individual assemblies, but not implemented in Unity. The _current directory_ is the same as with Unity, however. The other paths point to the shadow copies of the dlls.

The VBCSCompiler is also started by Unity, but its current directory points to the editor installation and executing assembly is in a temporary folder called AnalyzerAssemblyLoader. None of the paths in this case are useful for user configuration.

**Conclusion**
So it seems the only way to specify a configuration file would be via a well-known path such as the users home directory. This however doesn't make sense for project-specific configuration. A better solution is most likely a custom attribute that needs to be applied to members, classes or assemblies.



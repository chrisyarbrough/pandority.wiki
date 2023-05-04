## Access user configuration files in the generator
Source generators can use the "Additional Files" option of the Roslyn compiler.

### csc.rsp file
In the client Unity project, create the file: `Assets/MyFile.txt`
and add some arbitrary content.

Create the file `Assets/csc.rsp` and add the content:
`/additionalfile:"Assets/file.txt"`

Unity will pass the csc.rsp file to the C# compiler to configure its options. One of these options is the "additional files" entry.

In the source generator code, use `GeneratorExecutionContext.AdditionalFiles` to retrieve the path and content of the file.

### Unity project settings
Alternatively, add `/additionalfile:"Assets/file1.txt","Assets/file2.txt"` to the "Additional Compiler Options" in the player settings.

Other variations seem to be supported:

`-additionalfile:"Assets/file1.txt";"Assets/file2.txt"`

`-additionalfile:Assets/file.txt -additionalfile:Assets/file2.txt`

-> Files added via the project settings seem to be only recognized in Unity, not in Rider.


### Special file extension in Unity
Create file named MyFile.Pandority.additionalfile in the Assets directory and it will also be added to the additional files.
-> This file seems to be the only which is recognized in all compiler contexts.

### References
https://github.com/dotnet/roslyn/blob/main/docs/analyzers/Using%20Additional%20Files.md
https://docs.unity3d.com/2021.3/Documentation/Manual/CustomScriptingSymbols.html
https://docs.unity3d.com/2021.3/Documentation/Manual/dotnetProfileAssemblies.html
https://docs.unity3d.com/ScriptReference/Compilation.ScriptCompilerOptions.RoslynAdditionalFilePaths.html
Start Unity at least once to compile the code and ensure there are no errors (Unity needs to generate temporary Bee files)
Run the command like this:

```
dotnet exec /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/csc.dll @/Users/myuser/myproject/Library/Bee/artifacts/200b0aEDbg.dag/TheClientAssembly.rsp
```


As a replacement for Debugger.Launch add some waiting code:


`bool loop = true; while(loop) Thread.Sleep(10);`


Tasks or something else will probably work the same.
While the compiler is stuck on the infinite loop attach the debugger. Pay attention to the file paths, as there are usually multiple processes running (Unity + IDE):

<img width="1810" alt="upload_2023-5-3_22-54-41" src="https://user-images.githubusercontent.com/17833862/236311225-ca3e7f03-1988-439e-98aa-a6cdaf3fa413.png">


Then, when the debugger hits a breakpoint within the infinite loop, use the evaluate/expression window of your IDE to set the variable to false and continue the code
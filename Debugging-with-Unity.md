Start Unity at least once to compile the code and ensure there are no errors (Unity needs to generate temporary Bee files)
Run the command like this:

```
dotnet exec /Applications/Unity/Hub/Editor/2021.3.21f1/Unity.app/Contents/DotNetSdkRoslyn/csc.dll @/Users/myuser/myproject/Library/Bee/artifacts/200b0aEDbg.dag/TheClientAssembly.rsp
```


As a replacement for Debugger.Launch add some waiting code:


`while (!Debugger.IsAttached) { Thread.Sleep(100); }`


Tasks or something else will probably work the same.
While the compiler is stuck on the infinite loop attach the debugger. Pay attention to the file paths, as there are usually multiple processes running (Unity + IDE):

<img width="1810" alt="upload_2023-5-3_22-54-41" src="https://user-images.githubusercontent.com/17833862/236311225-ca3e7f03-1988-439e-98aa-a6cdaf3fa413.png">

If the Debugger.IsAttached property never returns true although you believe it should be working, try this:
```
bool spin = true;
while (spin)
{
    Thread.Sleep(100);
}
```
And set a breakpoint in the body of the loop. Then, when the debugger hits the breakpoint, use the evaluate/expression window of your IDE to set the variable to false and continue the code.
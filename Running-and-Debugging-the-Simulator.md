## Running and Debugging the Simulator
Before proceeding, please follow the steps described by [this guide](https://github.com/Autodesk/synthesis/wiki/Simulator-Home) if you haven’t already.

### Running the Simulator
To run the simulator, launch the Unity project and open `MainMenu.unity`. Then, click the play button to begin running the simulator in the Unity editor.

![](images/RunningTheSimulator.PNG)

Quit execution at any time by clicking the play button again.

### Debugging the Simulator
When debugging code, it might be tempting to immediately write a `Debug.Log` statement to help diagnose the issue via Unity’s console output. While sometimes using the console is a valid approach, it is often more efficient to use Visual Studio’s debugger, as it provides more in-depth analysis tools than `Debug.Log` statements often can. More information about debugging in Visual Studio can be found [here](https://msdn.microsoft.com/en-us/library/y740d9d3.aspx). This section will cover using Visual Studio’s debugger with Unity.

First, open the source file you intend to debug. This guide will use `ObjectStateLinker.cs` as an example. The functionality of this file is not important for this section.

![](images/DebuggingTheSimulator1.PNG)

Add breakpoints to indicate where the code should halt during execution. After you have placed your breakpoints, click the “Attach to Unity” button.

![](images/DebuggingTheSimulator2.PNG)

Finally, start the simulator in the editor. When a breakpoint is hit, Visual Studio will allow you to inspect variables within the scope of the current frame. To continue code execution, click “Continue.” To stop debugging, click the stop button.

![](images/DebuggingTheSimulator3.PNG)

Now you're ready to continue to the next section: [Using GitHub to Submit Your Changes](https://github.com/Autodesk/synthesis/wiki/Using-GitHub-to-Submit-Your-Changes).
## *DEPRECATED*


***
## Overview
The general process for using the emulated WPILib is to add the library to your application, then initialize the simulator.

**Note: ** All BXD: Synthesis executable files were built using [Visual Studio 2012](http://www.microsoft.com/en-us/download/details.aspx?id=34673).  If you are planning to use C++ code interpretation then this is the suggested IDE.  The Java portions were written in the [Eclipse IDE](http://eclipse.org/downloads/), and the Java tutorials are for Eclipse as well. 

## C++
The Emulated WPILib library for C++ is located at lib/EmulatedWPILib.lib, while the includes are located at include/EmulatedWPILib.  Both are located inside the BXD: Synthesis install directory.  These two items have to be added to your compiler options.
Once you have added the library to the linker and added the include directory the next step is to create the main robot class.  Include WPILib.h and emulator.h, then create a class that inherits from the SimpleRobot class.  After this you have to register the class with the emulator and define a team number.  To define a team number you have to create the global constant int TEAM_ID and set it to your team number.  To register the main robot class you have to call the macro START_ROBOT_CLASS.  Example below.
```C++
#include "WPILib.h"
class TestRobot : public SimpleRobot 
{
};
#include <emulator.h>
const int TEAM_ID = 9999;
START_ROBOT_CLASS(RobotDemo);
```
**Visual Studio Setup**
> The Emulated WPI Library includes and library can be added to any C++ project, however since this doesn't use the core Windows components directly it is possible to use an "Empty Project".  From an empty project right click and navigate to "Properties".
> 
> ![](https://git.autodesk.com/BXD/Aardvark-WPILib/raw/gh-pages/vs-find-props-tab.png)
>
> To add the includes go to "Configuration Properties, VC++ Directories" in the properties window and Edit the "Include Directories" entry.
> 
> ![](https://git.autodesk.com/BXD/Aardvark-WPILib/raw/gh-pages/vs-find-includes.png)
>
> Add a new include directory using the "New Line" ![](https://git.autodesk.com/BXD/Aardvark-WPILib/raw/gh-pages/vs-new-include.png) button, then set the contents of the include line to "include/EmulatedWPILib" inside your Synthesis install directory.
> 
> ![](https://git.autodesk.com/BXD/Aardvark-WPILib/raw/gh-pages/vs-set-include.png)
>
> Save the changes in the "Include Directories" window, and edit the "Library Directories" entry in a similar way as the "Include Directories" entry.  Instead of adding the "include/EmulatedWPILib" directory though, add the "lib" folder inside your Synthesis install directory.
> 
> ![](https://git.autodesk.com/BXD/Aardvark-WPILib/raw/gh-pages/vs-set-libdir.png)
>
> To add the library go to "Configuration Properties, Linker, Input" in the properties window and edit the "Additional Dependencies" line.
> 
> ![](https://git.autodesk.com/BXD/Aardvark-WPILib/raw/gh-pages/vs-find-linker.png)
>
> Add the line "EmulatedWPILib.lib" to the text field, then save the dependency list.
> 
> ![](https://git.autodesk.com/BXD/Aardvark-WPILib/raw/gh-pages/vs-set-lib.png)
>
> Save all the project settings and you are ready to go.

## Java
The Emulated WPILib binary for Java is located at lib/EmulatedWPILib.jar inside the BXD: Synthesis install directory.  This library uses the [Java Native Access](https://github.com/twall/jna) library to interface with the C++ emulator module, included inside the library.  This library must be included on the project's classpath, see below for IDE-specific details.
Once the library has been added the next step is to create a main robot class that subclasses edu.wpi.first.wpilibj.SimpleRobot.  After creating the main robot class the project must be configured to run the emulator.  To do this invoke the com.autodesk.bxd.EmulatorControl.start function, with the parameters of your team ID and the main robot class.  An example of this can be seen below.
```import com.autodesk.bxd.EmulatorControl;
import edu.wpi.first.wpilibj.SimpleRobot;

public class TestRobot extends SimpleRobot {
	public static void main(String[] args) {
		EmulatorControl.start(9999, TestRobot.class);
	}
}
```
**Eclipse Setup**
> To include the Emulated WPILib binary right click on your Java project, and choose "Build Path", then "Add External Archives".  In the dialog that has popped up select the EmulatedWPILib.jar file.
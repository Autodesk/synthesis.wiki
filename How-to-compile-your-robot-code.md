## *DEPRECATED*

# How to compile your C++ code:
### Requirements:
* Microsoft Visual Studio
* EmulatedWPILib.lib 
* DriveSynthesis.jar
* Most Recent Unity Build for Synthesis

***

### Procedure:
1. To program your robot in C++ for the simulator, open your IDE and create a new project. This tutorial will be for Visual Studio 2012; adapt the steps to fit your programming environment. If you do not use Visual Studio 2012, you need to download the Visual Studio 2012 redistributable binaries. Install both the x86 and the x64 versions.
 
2. Locate EmulatedWPILib.lib in your Synthesis installation directory. Right click on your project and enter Properties > VC++ Directories. Edit the Library Directories to include the folder containing EmulatedWPILib.lib.
 
3. In the VC++ Directories settings, add the include folder found in your Synthesis installation folder to the Include Directories.
  
4. Right click on your project and enter Properties > Linker > Input and add EmulatedWPILib.lib to the Additional Dependencies. 
 
5. Add your source code to the project. Example source code has been included with your Synthesis installation. 

6. Finally, set your configuration to build for Release, and compile your code. You can now run it via SynthesisDriver.jar or by double clicking on the executable.

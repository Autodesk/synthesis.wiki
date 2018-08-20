## *DEPRECATED*

# Driver Station Tutorial:
## This is a step by step process in order to get the 2015 NI Driver Station for FIRST Robotics to work directly with our simulator. 
**Notice: The process is different for the different versions of windows so please pay close attention to the version details.**
**WARNING: YOU WILL NEED TO USE THE SAME TEAM NUMBER THROUGHOUT THIS ENTIRE PROCESS!**

***

## Windows: (Compatible with 7, (8 & 10))
**Requirements:**
* Synthesis Driver jar Executable
* 2015 NI DriverStation
* Unity Build
* Eclipse **or** Netbeans IDE **or** C++ Compiler

***

## Process:
### 1. Run the 2015 NI DriverStation software 
### 2. Set the DriverStation team number to your team number
 

### 3. Install the Loopback Adapter

* Open Device Manager and go to Actions -> Add legacy Hardware (Note: Please select the computer name before going to Actions -> add legacy Hardware.)
 

* Select Install the Hardware manually from my computer

* Scroll down the list and find Network Adapters: Common hardware types -> Network Adapters

* Then Navigate to Microsoft -> Microsoft KM-TEST Loopback Adapter (Windows 8+10) OR Microsoft Loopback Adapter (Windows 7) 
 
### 4. Find the name of the loopback adapter
* Open the networks and sharing center 

* Open Change adapter settings
 

* Record the name of the adapter listed as Microsoft KM-TEST Loopback Adapter (Windows 8+10) OR Microsoft Loopback Adapter (Windows 7) 

### 5. Run Synthesis Driver Executable 

* While running your robot code via the command line can be a viable option, it may be preferable to use the robot code GUI provided with your Synthesis installation. To use it, locate DriverSynthesis.jar and double click on it.

* Before you run your robot code, you must configure your loopback adapter. Follow the instructions found on the tutorial for setting up the loopback adapter, but instead of running SetupLoopbackAdapter.jar, in the GUI, go into File -> Setup Loopback Adapter. 

* When you click on it, enter in your loopback adapter name (recorded in previous step) and your team number (same as set in DriverStation). If you have already entered settings previously, you will be prompted to use those.

  
* To locate your robot code, either type in the full path to your robot executable in the text box at the bottom, or navigate to it by clicking File -> Load from Executable. From this screen, navigate and select your robot code 

* Click Open and the text box at the bottom should update to display the path to your robot code

**Note: Your robot code can also be compiled and packaged in a .jar file as well as a windows executable (.exe). Just select the .jar file and continue following the same instructions.**

* Click start.

### 6. Plug in joysticks and run current version of the unity build!
 

* Your robot code should start. To stop the robot code, click Stop, and to reload it click Reload. You’ve successfully run your robot code with SynthesisDrive and can now control your robot with FRC Driver Station.

**Note: While closing SynthesisDrive generally quits your robot code executable, occasionally, if SynthesisDrive is forcefully quit, your robot code may not be stopped. If your driver station continues to run after SynthesisDrive is closed, enter your Task Manager -> Processes and locate your robot code executable. Click End Process**
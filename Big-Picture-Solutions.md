## *DEPRECATED*


# WPILie (old WPI Libraries)

## What is it?
The WPILie is a re-implementation of the WPI Library files so that we do not have to use the FPGA and instead of actually transmitting packets we will instead share data within the native programs and not over a network protocol like UDP and saving it to FPGA RAM. We need this in order to simplify everything and to fully implement this well. We have chosen to focus on this instead of rewriting the old WPI Libraries because this will be more time efficient and it will work towards our development of a new simulator.


***



## Overview
(All of this can be found in our 2015 Synthesis 3.0 plan)
### Synthesis WPILib
Synthesis WPILib would be a modified version of the 2014 WPI Libraries that are supplied for programming the robot for that season. Because of small modifications and changes to the 2014 Libraries we can now use them to compile 2015 code. Because of changes that already take place, it may be more versatile and efficient if we re-structure the Libraries to include Emulator implementation directly into the header files. This means that you are no longer reliant on the WPILib that is provided with the first plugins. This restriction would likely be done with a couple of people if not a single person that would review every single SRC file in the Aardvark-WPILib and restructure them to pull data directly instead of using FPGA RAM which would ideally but cut out of the project.

### DriverStation
For the new DriverStation we wish to create a way for people to interface with the robot either through the true FRC DriverStation supplied by NI OR through the simulator in which we can create a way to physically interact with buttons. If we plan to use VR the second option sounds ideal in order to supply enough features for someone to drive the robot to its fullest extent.

### Translation with WPI Libraries 
Inside of the WPI Library we can interpret everything that we are currently interpreting with the FPGA and sending to the WPILib. Removing the true Unity Packet, State Network Packet and FRCNet Packet in favor or re-writing WPI Libraries to handle everything. Ideally the header files would be completely changed and we would be able to change it slightly as the time progresses through the internship.

***
## Why is this the solution?

This is a solution because instead of now using the 2014 libraries and trying to remake everything to fit neatly inside of it and configure it in a way it was not meant to, now we are using the true 2015 libraries and instead from now and on we will make small changes to our own modified version of this. What this means is that we will now be able to view our own WPI Library system and efficiently work with it and our JNA/ JNI in order to correctly call methods and implement the 2015 version of JAVA. This is the solution over modifying the Aardvark-Libraries because this is more time efficient and provides a better learning experience as well as an overall improvement to how the simulator runs and works with the code. You will eventually no longer need a sketchy loopback adapter.

***
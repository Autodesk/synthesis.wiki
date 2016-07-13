-- Developer information about Aardvark-Lie --

tl;dr The WPILib classes you are familiar with (such as SampleRobot and
Encoder) call methods from a deeper part of WPILib, which have been 
reimplemented to modify a data structure that stores the state of the
robot. This data structure should be synced with the simulator.

- WPILib -

Layer I
A very zoomed out look at WPILib would reveal that it is split into
three layers. The top and most visible layer is the API you are
already familiar with, defining classes to control and interact
with various components of the robot and RoboRIO. This includes
classes such as:
- SampleRobot
- Encoder
- CANTalon
etc...

Layer II
The second layer of WPILib defines the methods that are called to
perform basic operations on the RoboRIO, such as set a PWM rate,
send a message over the CAN protocol, or read the value of an
Encoder. Both the C++ implementation of WPILib and Java interface
call these methods to interact with the RoboRIO. This layer is 
referred to as HAL. Examples of methods included in this layer
are:
- allocatePWMChannel
- getCounterPeriod
- spiSetSpeed
etc...

Layer III
The third and deepest layer of WPILib. This layer is the controller
for the RoboRIO. This layer is closed source except for headers
supplied by National Instruments. These classes and methods read/write
directly to the RoboRIO's registers, and volatile memory locations to
control and poll the various components of the RoboRIO and robot.

- WPILie -

To rewrite WPILib in a way that can be used to control the simulator
can be done by reimplementing one of the three different layers. For
the development of Synthesis 0.1.0.0 (the 2014 version), Layer III
was reimplemented. The unmodified WPILib API could be used to control
the robot fairly effectively, but due to the closed source nature of
Layer III, the reimplementation was complicated and documentation was
limited.

We later tried to reimplement Layer I to input/output the state of the
robot to our own data structure, but due to the size of WPILib and its
use of POSIX libraries, the implementation was incomplete. It became 
clear that implementing Layer II was the best option, as with a 
reimplementation of Layer II would make a Java implementation of WPILie 
easy.

Layer II was mostly reimplemented, and the reimplementation can be found
in the Aardvark-GoldenGate project. It is by no means complete and much 
remains unimplemented, but the most basic features, such as PWM outputs
and Encoder inputs, have been implemented.

The WPILib headers had to be modified to account for the Windows 
environment that it would be running on (as opposed to the Linux 
environment of a RoboRIO.) These modified headers and sources can be 
found in the Aardvark-WPILie project.

- What needs to be done -

* Network tables
* Cleaner implementation of NetworkCommunication (Simulator -> Driver Station)
* HAL
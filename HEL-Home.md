# FRC Robot Code Emulation

## Overview
The emulator is the Synthesis tool designed to help users test their FRC robot code. Users can upload their own user code as the FRCUserProgram they would normally deploy to the RoboRIO. Its communication with hardware will then be redirected to the engine for simulation and testing.

## Hardware Emulation Layer
The core of Synthesis's emulator is HEL. HEL is a reimplementation of the Ni FPGA which runs on the RoboRIO which runs in an ARM virtual environment rather than the RoboRIO and interfaces with a simulation rather than hardware. This allows robot code to run on users' computers and to communicate with Synthesis. This lower layer of robot code runtime was chosen for re-implementation to enable compatibility across new releases of WPILib and other external solutions. This is a new system that has been integrated into Synthesis, replacing older versions of the emulator such as the HELBuildTool and prior solutions.


FRC user code interfaces with WPILib, which is a high level library built on HAL (the RoboRIO's hardware abstration layer). In turn, HAL is built on the Ni FPGA, which interfaces with hardware. Ni FPGA code is available as a set of header files, which contain pure abstract classes that HEL implements using derived classes. So where HAL calls Ni FPGA functions which normally communicate with hardware, those calls instead use HEL's implementation which communicate with its core, a `RoboRIO` Singleton instance which handles the data. 

Reading into that `RoboRIO` instance, background threads serialize and deserialize data as JSON to communicate with Synthesis's engine over TCP. They update `RoboRIO` with received data such as joystick and encoder inputs while transmitting outputs such as PWM signals to the simulated robot. 


| Library                        | Supported Version |
|--------------------------------|-------------------|
| WPILib (C++; Java coming soon) | v2019.3.2         |
| NI Libraries                   | v2019-12          |

## Engine and Exporter Integration

The emulator communicates with the engine over TCP sockets, serializing and deserializing data as JSON. Although HEL may be able to support emulation of a given input or output, it is only valuable if it can interface with the simulation, which can supply the user with feedback on their code and robot designs. Additionally, the engine uses the robot model exported using Synthesis's robot exporter tool for its own simulation and generation and implementation of data used in communication with HEL. In terms of emulation, the robot exporter tool is used to specify which outputs and inputs are attached to which parts of the robot. So as features are added to HEL to interface with robot code, features must also be added to the engine and robot exporter to interface with HEL. 

## Scope of Emulation and Simulation

Since HEL is a re-implementation of  the Ni FPGA, it has the potential to support all RoboRIO inputs and outputs, including network data from the FRC Driver Station such as alliance station ID. Currently, HEL and the engine support: 
* Talon SRX and Victor SPX CAN outputs
* PWM header outputs to motor controllers
* Gamepad inputs
* Encoder inputs (drive train encoders only)
* Match information 
	* Robot mode
	* Alliance station ID
	* Enabling/disabling
	* Game specific messages

In the future, HEL and the engine will be expanded to support more features.

## Diagnosing and Debugging Issues

Please feel free to use email or our forums to ask us questions, but if interested, here are some tips to help diagnose and debug issues. In the future, a view will be added to Synthesis to see more detailed information on specific RoboRIO states, but for now, users will have to manually watch localhost ports 11000 and 11001 respectively for those inputs and outputs. After you use Synthesis to upload and start your robot code, you may have to kill the main Synthesis task in Task Manager (keeping QEMU running) to watch those ports over TCP with a script such as [this](https://github.com/Autodesk/synthesis/blob/master/emulation/hel/scripts/receieve_data.sh). More scripts that can help accomplish some of these tasks can be found [here](https://github.com/Autodesk/synthesis/tree/master/emulation/hel/scripts); the most helpful of which ([login.sh](https://github.com/Autodesk/synthesis/blob/master/emulation/hel/scripts/login.sh)) allows users to SSH into the virtual machine just like one might with a RoboRIO. 
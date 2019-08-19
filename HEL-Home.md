# FRC Robot Code Emulation

## Overview
The emulator is the Synthesis tool designed to help users test their FRC robot code ([Getting started with FRC control system](https://wpilib.screenstepslive.com/s/currentCS "FRC Control System")). Users can upload their own user code as the FRC user programs they would normally deploy to the RoboRIO. Its normal communication with hardware is then redirected to the [engine](https://github.com/Autodesk/synthesis/tree/master/engine "Engine Source") for simulation and testing.

## HEL - Hardware Emulation Layer
The core of Synthesis's emulator is HEL. HEL is a reimplementation of the NI FPGA, which normally runs on the RoboRIO, that instead runs in an [ARM](https://github.com/Autodesk/synthesis/tree/master/emulation/emulator_building.md "Building the Emulator") or x86 virtual environment and interfaces with a simulation. This allows robot code to run on users' computers as a normal application and to communicates with Synthesis. Emulating this low layer of robot code runtime enables compatibility across new releases of WPILib and other external solutions.

HEL is a re-implementation of the NI FPGA, which normally runs on the RoboRIO. FRC user code interfaces with WPILib, which is a high-level library built on HAL, the RoboRIO's hardware abstraction layer. In turn, HAL is built on the NI FPGA, which interfaces with hardware. NI FPGA code is available as a set of header files, which can be found on GitHub [here](https://github.com/wpilibsuite/ni-libraries). These headers contain pure abstract classes which HEL re-implements using derived classes. Where HAL would calls NI FPGA functions to communicate with hardware, in Synthesis, those calls use HEL functions which to manage emulated RoboRIO state in a Singleton instance. 

The user program calls functions to set this emulated RoboRIO's outputs, which are then transmitted to the Synthesis engine using [gRPC](https://grpc.io/ "gRPC Home Page"). The engine responds with simulated input values, which are likewise mapped into the emulated RoboRIO. 

| Library            | Supported Version |
|--------------------|-------------------|
| WPILib (C++; Java) | v2019.4.1         |
| NI Libraries       | v2019-12          |

## Engine and Exporter Integration

Although HEL may support emulation of a given input or output, it must interface with the engine simulation, which uses the user program to control the robot model and emulate RoboRIO inputs. This robot model was generated using Synthesis's [robot exporter tool](../exporters/robot_exporter "Robot Exporter Source"). In terms of emulation, the robot exporter tool is used to specify which inputs and outputs are attached to which parts of the robot. This means that as features are added to HEL, they must must also be added to the engine and robot exporter. 

## Scope of Emulation and Simulation

ince HEL is a re-implementation of the NI FPGA, it has the potential to support all RoboRIO inputs and outputs, including network data from the FRC Driver Station such as alliance station ID. Currently, HEL and the engine support: 
* Talon SRX, Victor SPX, and Spark MAX CAN motor controller outputs
* PWM header and MXP outputs to motor controllers
* Gamepad inputs
* Encoder inputs (drive train encoders only)
* Match information 
	* Robot mode
	* Alliance station ID
	* Enabling/disabling
	* Game specific messages

In addition, users can view outputs and edit inputs for the following I/O in the Emulation Robot IO Panel:
* Digital headers and MXP inputs and outputs
* Analog headers and MXP inputs and outputs
* Relays
* The RoboRIO user button 

This panel also gives them access to their user program print-outs.

In the future, HEL and the engine will be expanded to support more features.

## Diagnosing and Debugging Issues

Please feel free to use email or our forums to ask us questions, but if interested, here are some tips to help diagnose and debug issues. 

The emulation driver station within the emulation tab in Synthesis provides feedback on the various connection statuses to the virtual machine. The robot IO panel also gives users access to the various inputs and outputs HEL supports. Additionally, there are several scripts that can help accomplish some tasks useful in development. They are located [here](https://github.com/Autodesk/synthesis/tree/master/emulation/hel/scripts); the most helpful of which ([login.sh](https://github.com/Autodesk/synthesis/blob/master/emulation/hel/scripts/login.sh)) allows users to SSH into the virtual machine just like one might with a RoboRIO. 
### *DEPRECATED*

The fake robot implementation consists of three main components.  The first of these is the fake FPGA implementation that allows the user's program to communicate with a virtual FPGA, which provides a way for the emulator to determine the current output values, and also feed the program input values.  The second component is the fake robot to driver station network communication layer.  This serves to make the emulated robot appear like a real robot to the driver station, and visa-versa.  The last component is the state network, which allows the emulator to sync its current state with an external program (such as the Aardvark Game Simulator)

#### Fake FPGA
The Fake FPGA component consists mainly of a large block of memory allocated inside the operating system that represents the memory of the FPGA.  Accessors for this memory are implemented according to the specification in NiFpga.h in the file NiFpga.cpp.  Taking memory addresses from WPILibJ each value in the individual module classes (tDIO, tAI, etc.) is mapped to the proper place in the virtual memory.

Some input values do not have a specific memory address, so an additional set of special cases is needed to read these values.  These special cases are handled by overriding the default behavior of the NiFpga_ReadU32 function so that when a "special" address is requested the correct "special" value is returned.
The second set of special cases are the memory writes that cause, for example, an encoder to be reset.  These are handled by overriding the default behavior of the NiFpga_WriteU32 function so that "special" addresses cause the correct "special" action.

Special feature wise this implementation can be found lacking.  SPI, I2C, DIO Filters, and FPGA FIFO queues are all not supported due to either the complexity (SPI, I2C) or the unknown usage (DIO Filters, FIFO queues).  However interrupts are an essential part of the WPILib system mainly because they are used for the Notifier type.


##### Fake Interrupt System
The NI Interrupt system is quite a mess to implement.  There are four main functions in the FPGA that deal with interrupts.  These are ReserveIrqContext, UnreserveIrqContext, WaitOnIrqs, and AcknowledgeIrqs.  Of these four the two reservation functions were left doing nothing, and the acknowledge function was left unimplemented, due to not knowing a good way to implement it.  The only remaining method if the WaitOnIrqs method, which as the name proclaims, waits on up to 32 interrupts as specified by the bitmask supplied to it.

The way this waiting was implemented was by storing a list of waiting semaphores for each possible interrupt (so 32 lists) and adding a semaphore to the proper lists whenever WaitOnIrqs is called.  The caller then waits on the semaphore to be signaled, and once signaled removes itself from the wait queues.

The other half of the system is the actual signaling.  This is done by looping through every waiting semaphore for every signaled interrupt and notifying it of an update.  Since reading and writing to the wait queues is locked the signal function finishes notifying all its waiting threads before the waiting threads continue execution.

The other portions are just the classes for interrupt systems.  tInterrupt is the interrupt configuration for digital IO pins.  tInterruptManager lets you wait on an interrupt until a callback occurs.  tAlarm signals the alarm interrupt after a set interval.  tAnalogTrigger are analog interrupts.  The analog and digital interrupts are implemented by checking each interrupt when an update event is sent to the analog or digital module.

##### PWM Decoding
Since every type of PWM module has a different set of PWM tuning values getting an output power from a PWM value is difficult.  However WPILib reports the type of each module through NIUsageReporting.  By overriding the nUsageReporting::report function and storing the motor types for later decoding.  The PWMDecoder type then retrieves the reported type and PWM value for a specific port and module and decodes it using the same constants WPILib used to encode the value.

#### Fake FRC Network Communication
The fake FRC network communication library is implemented primarily in FRCNetImpl.cpp.  Some important notes are that it doesn't support dynamic user data, and doesn't support Enhanced IO.  In general it is simply a thread that reads a packet from the driver station, stashes it in local memory, then broadcasts a robot to DS packet that is also stored in memory.  To send data to the driver station you simply lock the robot to DS packet memory, change it as needed, then unlock it.  To read a packet you lock the DS to robot packet memory, make a copy into a new structure, then unlock the memory.

As of 2015, the protocol changed. To address this, the data sent and received from the driver's station is converted from the new 2015 format to the old 2014 format for compatibility. The conversion occurs in FRCNetImpl.cpp. The documentation and data structures for the new protocol is located in FRCNetImpl.h 

#### State Network
The state network simply broadcasts a copy of the output values from the Fake FPGA over UDP port 2550 to some client.  It uses the OutputStatePacket structure specified in StatePacket.h, in LITTLE ENDIAN format.  It also accepts InputStatePackets on UDP port 2551 that specify current raw values for the various sensors.
The new robot save format will use a single .robot file.
It will embed [.stl](https://en.wikipedia.org/wiki/STL_(file_format)) data in a custom file format that will also keep track of joints. Support for colors may or may not be added.

The .robot file will save data in a modular format beginning with a header:

    1 byte  :  uint8  -  major version number
    1 byte  :  uint8  -  minor version number
    1 byte  :  uint8  -  patch version number
    1 byte  :  uint8  -  internal version number
    76 bytes:  char   -  ' ' characters (0x20)

Each modular section of the file will be headed with this section:


    //ids are as follows:
    //for image :0000
    //for .stl : 0001
    //for .stl attributes (fields only) : 0002
    //for joints : 0003
    //for joint attributes/drivers (robots only) : 0004
    4 bytes   :  Uint32  -  id of the section
    4 bytes   :  Uint32  -  number of bytes in the section

Here are the different sections that can exist in the file:

Embedded bitmap image:

    X bytes   :  ?????   -  image data


Embedded .stl data with extra data for assembly position:

    4 bytes   :  Uint32  -  number of .stl meshes
    
    //repeating .stl part meshes and extra data
    4 bytes   :  Uint32  -  id for the .stl mesh
    4 bytes   :  float   -  [0, 0] of the transformation 4x4 matrix of the part origin and assembly origin
    .
    . //all of the 14 other floats
    .
    4 bytes   :  float   -  [3, 3] of the transformation 4x4 matrix4 of the part origin and assembly origin
    //.stl part mesh
    80 bytes  :  ASCII   -  .stl header
    4 bytes   :  Uint32  -  number of facets
    //repeating for each facet of the .stl
    4 bytes   :  float   -  normal x
    4 bytes   :  float   -  normal y
    4 bytes   :  float   -  normal z
    4 bytes   :  float   -  point 1 x
    4 bytes   :  float   -  point 1 y
    4 bytes   :  float   -  point 1 z
    4 bytes   :  float   -  point 2 x
    4 bytes   :  float   -  point 2 y
    4 bytes   :  float   -  point 2 z
    4 bytes   :  float   -  point 3 x
    4 bytes   :  float   -  point 3 y
    4 bytes   :  float   -  point 3 z
    2 bytes   :  Uint16  -  attribute data //this is where color is saved for the .stl see note about color below


Special attribute data for the .stl referenced by id:

    4 bytes   :  UInt32  -  number of special attributes
    
    //for each special attribute
    4 bytes   :  UInt32  -  id of the .stl that this attribute applies to
    2 bytes   :  UInt16  -  type of attribute being stored
    //the format of attribute data varies.


Joint data:

    4 bytes   :  Uint32  -  number of joints

    //for each joint
    4 bytes   :  UInt32  -  id of the joint

    //for each rotational joint:
    2 bytes   :  UInt16  -  show that joint is a rotational joint
    4 bytes   :  Uint32  -  parent part id
    4 bytes   :  Uint32  -  child part id
    4 bytes   :  float   -  x of vector normal to the plane of rotation
    4 bytes   :  float   -  y of vector normal to the plane of rotation
    4 bytes   :  float   -  z of vector normal to the plane of rotation
    4 bytes   :  float   -  point of axis x relative to parent part
    4 bytes   :  float   -  point of axis y relative to parent part
    4 bytes   :  float   -  point of axis z relative to parent part
    4 bytes   :  float   -  degree of freedom clockwise
    4 bytes   :  float   -  degree of freedom counter-clockwise //standard to make both pi radians for full circle mobility
    
    //for each linear joint:
    2 bytes   :  UInt16  -  show that joint is a linear joint
    4 bytes   :  Uint32  -  parent part id
    4 bytes   :  Uint32  -  child part id
    4 bytes   :  float   -  x of vector parallel to the movement
    4 bytes   :  float   -  y of vector parallel to the movement
    4 bytes   :  float   -  z of vector parallel to the movement
    4 bytes   :  float   -  point of connection x relative to parent part
    4 bytes   :  float   -  point of connection y relative to parent part
    4 bytes   :  float   -  point of connection z relative to parent part
    4 bytes   :  float   -  cm of freedom in the direction of the defining vector
    4 bytes   :  float   -  cm of freedom opposite the direction of the defining vector

    //for each cylindrical joint:
    2 bytes   :  UInt16  -  show that joint is a cylindrical joint
    4 bytes   :  Uint32  -  parent part id
    4 bytes   :  Uint32  -  child part id
    4 bytes   :  float   -  x of vector normal to the plane of rotation
    4 bytes   :  float   -  y of vector normal to the plane of rotation
    4 bytes   :  float   -  z of vector normal to the plane of rotation
    4 bytes   :  float   -  x of vector parallel to the movement
    4 bytes   :  float   -  y of vector parallel to the movement
    4 bytes   :  float   -  z of vector parallel to the movement
    4 bytes   :  float   -  point of axis x relative to parent part
    4 bytes   :  float   -  point of axis y relative to parent part
    4 bytes   :  float   -  point of axis z relative to parent part
    4 bytes   :  float   -  point of connection x relative to parent part
    4 bytes   :  float   -  point of connection y relative to parent part
    4 bytes   :  float   -  point of connection z relative to parent part
    4 bytes   :  float   -  cm of freedom in the direction of the defining vector
    4 bytes   :  float   -  cm of freedom opposite the direction of the defining vector
    4 bytes   :  float   -  degree of freedom clockwise
    4 bytes   :  float   -  degree of freedom counter-clockwise //standard to make both pi radians for full circle mobility

    //for each planar joint:
    2 bytes   :  UInt16  -  show that joint is a planar joint
    4 bytes   :  Uint32  -  parent part id
    4 bytes   :  Uint32  -  child part id
    4 bytes   :  float   -  x of vector parallel to the defining plane (see bottom of page)
    4 bytes   :  float   -  y of vector parallel to the defining plane (see bottom of page)
    4 bytes   :  float   -  z of vector parallel to the defining plane (see bottom of page)
    4 bytes   :  float   -  point of connection x relative to parent part
    4 bytes   :  float   -  point of connection y relative to parent part
    4 bytes   :  float   -  point of connection z relative to parent part
    4 bytes   :  float   -  degree of freedom clockwise
    4 bytes   :  float   -  degree of freedom counter-clockwise //standard to make both pi radians
    4 bytes   :  float   -  (0) cm of freedom in the direction of the vector (see bottom of page)
    4 bytes   :  float   -  (1) cm of freedom opposite the direction of the vector (see bottom of page)
    4 bytes   :  float   -  (2) cm of freedom forward perpendicular to the vector (see bottom of page)
    4 bytes   :  float   -  (3) cm of freedom backward perpendicular to the vector (see bottom of page)

    //for each ball joint:
    2 bytes   :  UInt16  -  show that joint is a ball joint
    4 bytes   :  Uint32  -  parent part id
    4 bytes   :  Uint32  -  child part id
    4 bytes   :  float   -  point of connection x relative to parent part
    4 bytes   :  float   -  point of connection y relative to parent part
    4 bytes   :  float   -  point of connection z relative to parent part
    4 bytes   :  float   -  degree of freedom clockwise 1
    4 bytes   :  float   -  degree of freedom counter-clockwise 1 //standard to make both pi radians
    4 bytes   :  float   -  degree of freedom clockwise 2
    4 bytes   :  float   -  degree of freedom counter-clockwise 2 //standard to make both pi radians
    4 bytes   :  float   -  degree of freedom clockwise 3
    4 bytes   :  float   -  degree of freedom counter-clockwise 3 //standard to make both pi radians

Joint Types:

    0000 - Rotational
    0001 - Linear
    0002 - Cylindrical
    0003 - Planar
    0004 - Ball


Properties of the joint, referenced by ID:

    //At the beginning of the section
    4 bytes   :  UInt32  -  number of joint attributes/drivers 

    //At the beginning of each joint attribute/driver
    4 bytes   :  UInt32  -  id of the joint that this attribute applies to
    2 bytes   :  UInt16  -  type of attribute being stored

    //attribute type ids are as follows, with their attributes:

    //Property enumerator translations
    //Wheel = 0 - not a wheel, 1 - normal, 2 - Omni, 3 - Mecanum
    //Friction = 0 - None, 1 - High, 2 - Medium, 3 - Low
    //Internal Diameter = 0 - One, 1 - PointFive, 2 - PointTwoFive
    //Pressure = 0 - psi60, 1 - psi20, 2 - psi10    
    //Stages = 0 - SingleStageElevator, 1 - CascadingStageOne, 2 - CascadingStageTwo, 3 - ContinuousStage1, 
    4 - ContinuousStage2
    //CAN or PWM - true = CAN, false = PWM

    No Driver //0000
 
    Motor //0001
    1 byte : boolean - CAN or PWM Ports
    //if CAN
    4 bytes : float  - CAN Port 
    //if PWM
    4 bytes : float  - PWM Port 
    
    1 Byte  : boolean -  Has Joint Limits
    //If has joint limits
    2 bytes : UInt16 - Friction 
    
    1 byte  : boolean - Is drive wheel
    2 bytes : UInt16 - Wheel 
    
    2 bytes : Ufloat - InputGear
    2 bytes : Ufloat - OutputGear

    Servo //0002
    2 bytes : float - CAN port
    1 byte : boolean - has joint limits
    //If has joint limits
    2 bytes : float - friction 

    Bumper Pnuematic //0003 
    2 bytes : float - Solenoid Port 1 
    2 bytes : float - Solenoid Port 2
    1 byte : boolean - has joint limits
    //If has joint limits
    2 bytes : float - friction

    2 bytes : UInt16 - Internal Diameter
    2 bytes : Uint16 - Pressure

    RelayPneumatic //0004
    2 bytes : float - Relay Port
    1 byte : boolean - has joint limits
    //If has joint limits
    2 bytes : UInt16 - Joint Friction
    
    2 bytes : UInt16 - Internal Diameter
    2 bytes : UInt16 - Pressure

    WormScrew //0005
    1 byte : boolean - CAN or PWM
    //if CAN
    2 bytes : float - CAN Port
    //if PWM
    2 bytes : float - PWM Port
    
    1 byte : boolean - has Joint Limits
    2 bytes : UInt16 - Friction
    
    DualMotor //0006
    1 byte : boolean - CAN or PWM
    //if CAN
    4 bytes : float  - CAN Port 1
    4 bytes : float  - CAN Port 2
    //if PWM
    4 bytes : float  - PWM Port 1
    4 bytes : float  - PWM Port 2
    
    1 byte : boolean - has joint limits
    //if has joint limits
    2 bytes : UInt16 - Friction 
    
    1 byte : boolean - Is Drive Wheel
    2 bytes : UInt 16 - Wheel
    4 bytes : float - Input Gear
    4 bytes : float - Output Gear


    Elevator //0007
    1 byte : boolean - Is PWM or CAN
    //if CAN
    2 bytes : float - CAN Port
    //if PWM
    2 bytes : float - PWM Port

    1 byte : boolean - has joint limits
    //If has joint limits
    2 bytes : UInt16 - Joint Friction
    
    1 byte : boolean - Has Brake
    //If has brake    
    4 bytes : float - Brake Port 1 
    4 bytes : float - Brake Port 2
 
    2 bytes : UInt16 - Stages
    4 bytes : float - Input Gear
    4 bytes : float - Output Gear



Backwards compatibility: the section ids and the number of bytes per section allow the program to always know what the bytes it is reading are part of. If the reader comes across a id it does not recognize it will skip that number of bytes, allowing for backwards compatibility.

Number of bytes in a section: normally stored as a Uint32, however if a 0 byte is read, the reader will assume that the next 8 bytes represent a long. This is in case the number of bytes would overflow a Uint32.

That is standard to all inventor .stl exports, However, because inventor does not save a default color, bit 16 will be used to save whether or not that triangle is part of the bumper for automatic color changes.

Color is currently not supported, but color will be saved in the following format:
 
    Color: color will be saved as 2 bytes:
     - Bits 0-4 encode the red.
     - Bits 5-9 encode the green.
     - Bits 10-14 encode the blue.
     - Bit 15 is a boolean saying weather this color should override the part's default color.
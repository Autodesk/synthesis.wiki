The new robot save format will use a single .robot file.
It will embed [.stl](https://en.wikipedia.org/wiki/STL_(file_format)) data in a custom file format that will also keep track of joints. Support for colors may or may not be added.

The .robot file will save data in a modular format beginning with a header:

    1 byte  :  uint8  -  major version number
    1 byte  :  uint8  -  minor version number
    1 byte  :  uint8  -  patch version number
    1 byte  :  uint8  -  internal version number


Each modular section of the file will be headed with this section:


    //ids are as follows:
    //for image :0000
    //for .stl : 0001
    //for .stl attributes : 0002
    //for joints : 0003
    //for joint attributes : 0004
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
    
    //for each rotational joint:
    2 bytes   :  UInt16  -  show that joint is a rotational joint //0000 is the id for rotational joint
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
    2 bytes   :  UInt16  -  show that joint is a linear joint //0001 is the id for linear joint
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


Special attribute for the joints referenced by id:

    4 bytes   :  UInt32  -  number of special attributes
    
    //for each special attribute
    4 bytes   :  UInt32  -  id of the joint that this attribute applies to
    2 bytes   :  UInt16  -  type of attribute being stored
    //attribute type ids are as follows:
    //friction : 0000
    //motor: 0001
    //spring: 0002
    //
    
    //the format of attribute data varies.
    
    //for friction
    4 bytes   :  float   -  friction coefficient of the joint
    
    //for motors
    2 bytes   :  ushort   -  enumerator of motor types:  0 - NoDriver, 1 - Motor, 2 - Servo, 3 - BumperPnuematic, 4 -  RelayPneumatic, 5 - WormScrew, 6 - DualMotor, 7 - Elevator


    4 bytes   :  float   -  speed of the motor attached to the joint
    4 bytes   :  float   -  torque of the motor attached to the joint
    
    //for springs
    4 bytes   :  float   -  resting position of the spring relative to the joint origin
    4 bytes   :  float   -  spring 
    4 bytes   :  Uint32  -  type of spring


Color: color is saved as 2 bytes, but the data that is important is the bits.
 - Bits 0-4 encode the red.
 - Bits 5-9 encode the green.
 - Bits 10-14 encode the blue.
 - Bit 16 is a boolean saying weather this color should override the part's default color.

Backwards compatibility: the section ids and the number of bytes per section allow the program to always know what the bytes it is reading are part of. If the reader comes across a id it does not recognize it will skip that number of bytes, allowing for backwards compatibility.

Number of bytes in a section: normally stored as a Uint32, however if a 0 byte is read, the reader will assume that the next 8 bytes represent a long. This is in case the number of bytes would overflow a Uint32.

That is standard to all inventor .stl exports, However, because inventor does not save a default color, bit 16 will be used to save whether or not that triangle is part of the bumper for automatic color changes.

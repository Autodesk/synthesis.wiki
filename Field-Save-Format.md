The new field save format will use a single .field file.
It will embed [.stl](https://en.wikipedia.org/wiki/STL_(file_format)) data in a custom file format that will also keep track of joints. Support for colors may or may not be added.

The .field file will save data in a modular format beginning with a header:

    1 byte  :  uint8  -  major version number
    1 byte  :  uint8  -  minor version number
    1 byte  :  uint8  -  patch version number
    1 byte  :  uint8  -  internal version number
    76 bytes:  char   -  ' ' characters (0x20)


Each modular section of the file will be headed with this section:

    //ids are as follows:
    //for image :0000
    //for .stl : 0001
    //for .stl attributes/colliders (fields only) : 0002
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
    2 bytes   :  Uint16  -  color data //See notes about color at the bottom
    4 bytes   :  UInt32  - ID of attribute data the STL implements

Special attribute data for the .stl referenced by id:

    4 bytes   :  UInt32  -  number of special attributes
    
    //for each special attribute
    4 bytes   :  UInt32  -  id of attribute data 
    2 bytes   :  UInt16  -  type of attribute being stored Color, Box Collider, Sphere Collider, Mesh Collider

        //Box Collider - 0000
    4 bytes : float - X scale
    4 bytes : float - Y scale
    4 bytes : float - Z scale
    4 bytes : float - friction
    1 byte  : boolean - Is Dynamic
    //If dynamic
    4 bytes : float - mass
    
    //Sphere Collider - 0001
    4 bytes : float - scale
    4 bytes : float - friction
    1 byte  : boolean - Is Dynamic
    //if dynamic 
    4 bytes : mass

    //Mesh Collider - 0002
    4 bytes : float - friction
    1 byte  : boolean - Is Dynamic
    //if dynamic 
    4 bytes : mass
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

Special attribute for the joint referenced by id:
    
    //for each special attribute
    4 bytes   :  UInt32  -  id of the joint that this attribute applies to
    2 bytes   :  UInt16  -  type of attribute being stored
    //the format of attribute data varies.
    
Joint Types:

    0000 - Rotational
    0001 - Linear
    0002 - Cylindrical
    0003 - Planar
    0004 - Ball

Color: color is saved as 2 bytes, but the data that is important is the bits.
 - Bits 0-4 encode the red.
 - Bits 5-9 encode the green.
 - Bits 10-14 encode the blue.
 - Bit 16 is a boolean saying weather this color should override the part's default color.

Backwards compatibility: the section ids and the number of bytes per section allow the program to always know what the bytes it is reading are part of. If the reader comes across a id it does not recognize it will skip that number of bytes, allowing for backwards compatibility.

Number of bytes in a section: normally stored as a Uint32, however if a 0 byte is read, the reader will assume that the next 8 bytes represent a long. This is in case the number of bytes would overflow a Uint32.

That is standard to all inventor .stl exports, However, because inventor does not save a default color, bit 16 will be used to save whether or not that triangle is part of the bumper for automatic color changes.

Info about planar joints: see this diagram https://www.dropbox.com/s/acf1xip89jynlxa/PlanarGuide.PNG?dl=0

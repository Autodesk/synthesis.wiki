The new field save format will use a single .Field file, with embedded .stl that tracks joints, meshes, and node properties. 
This will be the layout of the save data:
```
//0 Marked = Beginning and end of section marked by a string of 8 0s
//header for file
80 bytes  :  ASCII   -  header
4 bytes   :  UInt32  -  number of field elements

//Header for each property set
0 Marked  :  UTF8 String - id for property set
4 bytes   :  UInt32  - number of field elements in property set

//Attributes for each property type
2 bytes   :  boolean -  Shows if model is dynamic or not
4 bytes   :  float   -  Mass  
1 byte	  :  UInt 8  -  Surface Friction
2 bytes   :  boolean -  shows if it is box collider
2 bytes   :  boolean -  shows if it is sphere collider
2 bytes   :  boolean -  shows if it is mesh collider

//If a box collider
4 bytes   :  float   -  X scale 
4 bytes   :  float   -  Y scale 
4 bytes   :  float   -  Z scale
//end of box collider

//If a sphere collider
4 bytes   :  float   -  Scale
//end of sphere collider

//If a mesh collider
2 bytes   :  boolean -  shows if convex or not
//end of mesh collider

//repeating for each .stl part mesh
0 Marked  :  UTF8 String  -  property set id
0 Marked  :  UTF8 String  -  id for .stl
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
2 bytes   :  Uint16  -  color data 

//for each rotational joint:
2 bytes   :  boolean -  show that joint is a rotational joint
0 Marked  :  UTF8 String  -  parent part id
0 Marked  :  UTF8 String  -  child part id
4 bytes   :  float   -  vector normal to the plane of rotation Point 1 x
4 bytes   :  float   -  vector normal to the plane of rotation Point 1 y
4 bytes   :  float   -  vector normal to the plane of rotation Point 1 z 
4 bytes   :  float   -  vector normal to the plane of rotation Point 2 x
4 bytes   :  float   -  vector normal to the plane of rotation Point 2 y
4 bytes   :  float   -  vector normal to the plane of rotation Point 2 z
4 bytes   :  float   -  point of axis x
4 bytes   :  float   -  point of axis y
4 bytes   :  float   -  point of axis z
4 bytes   :  float   -  degree of freedom clockwise
4 bytes   :  float   -  degree of freedom counter-clockwise //standard to make both pi radians for full circle mobility
4 bytes   :  float   -  friction of the joint

//for each linear joint:
2 bytes   :  boolean -  show that joint is a linear joint
0 Marked  :  UTF8 String  -  parent part id
0 Marked  :  UTF8 String  -  child part id
4 bytes   :  float   -  Origin One x
4 bytes   :  float   -  Origin One y  //Two origins used to determine location and movement
4 bytes   :  float   -  Origin One z
4 bytes   :  float   -  Origin Two x
4 bytes   :  float   -  Origin Two y
4 bytes   :  float   -  Origin Two z
4 bytes   :  float   -  cm of freedom in the direction of the defining vector
4 bytes   :  float   -  cm of freedom opposite the direction of the defining vector
4 bytes   :  float   -  friction of the joint

//Robot Start Location:
4 bytes   :  float   -  X location of start location
4 bytes   :  float   -  Y location of start location
4 bytes   :  float   -  Z location of start location
```
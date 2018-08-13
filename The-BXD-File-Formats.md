The BXD file formats contain mesh and joint/field property data (taken from an assembly in Autodesk Inventor) that is used by Unity to build (mesh) models. More specifically, the .bxda file format contains mesh data while the .bxdj file format contains joint data, and the .bxdf file format contains field node data such as component friction, collider type, etc. All file formats are binary encoded to save space.


### BXDA
The first piece of data that the BXDA file format contains is the version number of the files, which was made to ensure that any given version of the API does not attempt to read BXDA files created for use with a different version. In doing so, we avoid errors.

Now comes the actual mesh data. Firstly, there are the flags. These flags (stored as bytes), indicate whether the given indices contain colors, textured coordinates, or normals. After this, the number of vertices are stored (note that in order to define triangles correctly, that number is divided by three). It then contains the actual vertices themselves. It does not store each vertex one after another, however. Because of the way indices and triangles work, vertices are stored like this: (1,2,3,  2,3,4) instead of: (1,2,3,   4,5,6). This is done because the triangles that compose the mesh may share vertices (triangle 1 and triangle 2 will share vertex 2, for example). If there are colors or texture coordinates, those are stored after each set of vertices as well.

After all of the vertex data is written, the facetCount (number of triangles) is stored. Since a triangle is composed of three vertices, this is calculated by dividing the total number of vertices by three. Following that, the triangle indices (references to the vertices stored above) are stored.


### BXDJ
As in the BXDA file, the BXDJ file begins with a version number. Following that, the file contains the total number of nodes (see the Object Model), which also indicates the number of joints needed to make the robot it was made for move. For each of these nodes, the following data is stored:
* Model ID of the parent node (note that the base node, the node that all the other nodes are child to, will not have a parent)
* Model ID of the current node
* If the current node has a parent (A.K.A: if the node is not the parent less, and joint less base node):
    * The DriverID of the current Node
    * An integer (converted to a byte) that indicated the kind of joint that should be on the rigidNode
    * JointDriver specific data that varies based on the kind of Joint it is (thats where the above). Typically, this is position and limit data. If you wish to know more the specifics, examine the source code for the desired joint driver.
After this, the BXDJ file contains a integer indicating the number of JointDrivers in the skeleton. In order for a robot to function however, more data is needed, so the BXDJ will contain the following data for each joint driver:
* DriveType (stored as a byte)
* Port 1 (a PWM/Solenoid Value that is referenced to make the JointDriver do something)
* Port 2 (a second port used for solenoids, because solenoids have two air inputs)
* Lower Limit (values that can be used to define things like piston forward/reversed positions)
* Upper Limit (see above)
* JointDriver meta information that is again, joint specific. At the moment, there is only wheel specific meta data.
* SensorPortNumberA (port a sensor is plugged into)
* SensorPortNumberB (the second port a sensor is plugged into, for encoders)
* SensorConvserionFactor (a generic conversion factor used to adapt sensors to the simulator, CPR in encoders)


###BXDF
Just like the BXDA and BXDJ files, the BXDF file begins with a version number. After that is a string representing the name of the field description. Following the field description is an Int32 representing the number of PhysicsGroups. For each PhysicsGroup, the following data is stored:
* ID/name of the PhysicsGroup.
* Type of collision that the PhysicsGroup has.
    * NONE (no collider)
    * MESH (mesh collider; precise collision)
    * BOX (box collider; collision approximated by a box)
* Friction value of the PhysicsGroup's material.
* Boolean determining if the PhysicsGroup is dynamic.
* Mass value of PhysicsGroup (only applies for dynamic PhysicsGroup).

After the PhysicsGroups data is an Int32 representing the number of field nodes (meshes), which is used to determine how many submeshes are referenced by the .bxdf file. For each field node, the following data is stored:
* ID/name of the node.
* ID/name of the parent PhysicsGroup.
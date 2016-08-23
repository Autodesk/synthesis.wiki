# Home Page
* Of Bullet and Unity
* Project details and build instructions
* Individual Files
  * GameFeatures
    * Controls
    * DriveJoints
    * FileSelector
  * Graphics
    * Button
    * BulletDebugDrawer
    * Camera
    * Mesh, Model, Shader
  * Scene
  * SimulationPhysics
    * BulletFieldDefinition
    * BulletRigidNode
    * Physics
  * Utility
    * AuxFunctions
    * BXDEstensions
    * MeshUtilities

### Bullet and Unitty
The unity project can, and has been, heavily referenced in the development of this project, as you will see if you look through both projects. The general architecture of both projects is similar, with differences only at the top and bottom of the composition hierarchy.

The difference at the top exists because unity runs in its own game engine, while ours is its own special snowflake. All of the tick, input, camera, and drawing logic is done ourselves. This doesn’t exist in the unity project because the unity environment hides this layer.
The difference at the lower levels (in terms of object composition) is due to the replacement of unity’s physx engine being replaced with bullet physics. These differences make themselves much more apparent, as the bullet library is built around being more classically object-oriented, with a proper type hierarchy, while unity works by adding generic components to things. This may not make sense now, but if you look through both of the projects, you’ll figure it out pretty quick.

Finally, Bullet physics focuses itself more around the mathematics and theory of the physics environment, while unity was made with practicality in mind. You will probably need to learn how transformation matrices and quaternions work, along with slightly more advanced math about vectors.

### Project details and build instructions
There are a few projects in the engine research folder, all of the bullet sharp development happens in the “Simulation_RD” project, while all of the openTK is in the “OpenTKbuild” project. I will only be covering the simulation project, as that is what I worked on.
When you download the project, you will need to do two things: get the DLLs necessary and the nugget packages. The nugget packages are the easy part; if you haven’t used these before, try to build the project and a quick loading screen displaying “getting nugget packages” or something of that sort. As for the DLLs, they might be in the Lib folder of the root of the project. If they are not, then most likely somebody moved them because they didn’t like the fact that there were compiled binaries in github. If this is the case, then Charlie is the person to talk to.
The project needs to be run in x64, as that is what the bullet library is compiled for. Both debug and release modes should work.

### Individual Files
This is where I’ll go over the source code of the Simulation_RD solution. All of the classes and methods have summary comments, and I’ve tried to make sure that anything weird or obscure is explained. This document is for further explanation, such that the code file does not become excessively cluttered.

#### GameFeatures
This folder contains all of the functionality of the simulator that isn’t directly related to the physics simulation.
##### Controls
This uses a dictionary with controls and keys to determine if the correct key for a control has been pressed, to allow for easy key bindings. This might not make much sense until you see how it is used, so I suggest viewing that.
This was made to copy the unity version. It works just fine, but if you really want to change it, nobody’s going to stop you.
##### DriveJoints
Contains just one static function for driving all the motors.
#####	FileSelector
This class is used to navigate through directories and select a file. There’s not much to it, really.

####	Graphics
As the name would suggest, this folder is concerned with the OpenTK part of the program. Most of the classes in this folder are unused and unfinished, left over from when the project was split into simulator and OpenTK research.

#####	Button
I tried to make a button class in OpenTK. The problem that I ran into was that in order to draw text in OpenTK you need to mess with textures and mapping and it’s just a hassle, so I stopped.

#####	BulletDebugDrawer
This is an implementation of a class in bullet that is then used by bullet to draw the world with OpenTK on command. All of the methods do exactly what they seem like they would do.
The sphere and sphere patch methods are not yet properly implemented, and kind of just have placeholder methods for now.

#####	Camera
This class controls the camera movement and calculations. It works by having the user determine a position and rotation, and spits out the projection matrix. It currently supports robot orbiting and free mode, though there is currently no way to switch between these during run time.

#####	Mesh, Model, Shader
These are the classes left over from the split between the simulation and OpenTK solution. You may see these types idly lying around the code in places, though they don’t do anything. I guess you can delete these if you feel like it.

####	Scene
This class contains the drawing functionality, handles IO, and manages the Physics class. It is a little messy, and could probably be cleaned a bit to not have all these primitives lying around.
In here, you may notice that the camera is controlled with the keyboard, though differently from the robot. In the unity version, the camera is controlled entirely by the mouse, and that is probably what this should move towards.
In addition, currently there is a mix of overloading and event listening. At some point, pick one and convert everything to it.

####	SimulationPhysics
This is where all the good stuff is. This contains definitions for the field and robot, as well as the overarching Physics class that encapsulates all of this stuff.
#####	BulletFieldDefinition
As the class name states, this defines a field in the bullet world. The way to create a field is to use the static FromFile method, which reads the BXDF properties to the base class, which is then use by the private CreateMesh method (which might need to be renamed) to actually create all the bodies.

This was copied almost line-by-line from the unity implementation.
Concerning the “This is a mess” part of the box shape collision: I was told that how unity does it is it uses the bounding box of the visual mesh shape and uses that, possibly with a scale modifier. What I have done here is calculated the Axis Aligned Bounding Box and used that, which should work for the most part.
If you load a field, you should see that everything is *slightly* off. I don’t know what causes this, good luck.
#####	BulletRigidNode
As with the BulletFieldDefinition, this is the bullet definition of a rigid node. The construction of this is a little more complicated: you have to modify the NODE_FACTORY of the RigidNode_Base such that it returns a type of BulletRigidNode, such that it can be converted when necessary. Then, enumerate through all of the child nodes and construct the rigid bodies and constraints for those individually.
Currently the BulletObject is of type RigidBody, though that was simply to make my life easier when figuring out development, as figuring out rigid bodies was our priority. In the future, this could be a soft body, in which case the CollisionObject type would allow both. However, then the normal joint types would not work, as soft bodies have their own constraints.
As for wheels, I kind of got somewhere. I have the cylinders properly constructed and translated, though I’m not sure if they’re being drawn wrong or actually rotated incorrectly.
Joints were terrible. It took me so long to figure it out, the main problem turned out to be that the mesh for the joints are centered around where the joint should be relative to the robot, not around zero. This caused problems because when I tried to make a proper bullet collision shape, the collision shape was centered around the origin. I managed to fix this by transforming the mesh shape against the center of the mesh, giving me the mesh centered around the origin, and then using the rigid body constructor to give the rigid body a default location where the shape originally was. This diagram explains the concept visually.













Currently only rotational/hinge joints are implemented, I briefly tried to do linear joints at one point but realized that a lot of other stuff was broken and so went on to do that.
Next: Joint Frames. These were terrible, and compounded by the fact that the shapes were in the wrong places. The GetFrames function might work now, but the manual usage of the pivots and axes from the rigid node seem to work for now. Remember, I have only tried this with wheels.
#####	Physics
This class actually contains all of the physics simulation objects and programming. Currently the world is a SoftRigidDynamicsWorld in case we need soft bodies. I just randomly picked collision dispatchers / constraint solvers as I was trying to fix the joints. World.Gravity is probably not correct, as 9.81 was too little and this works well enough for now, not sure what the exact scaling is.
Next, all the robot and field construction. This is more detailed in their respective classes, though the implementation is here. 
In Update, the physics is stepped by a time step, the robot can be reset, and joints are moved.
ExitPhysics kills the instance
ResetRobot resets the robot. This functionality was almost copied from unity, but I realized that just setting the robot’s nodes to zero while compensating for the joint offset works well enough.

####	Utility
#####	AuxFunctions
Currently just copied from the unity build, contains physics-based functions. If you were wondering how the robot orient worked, this would be where to find it. Also I’m not sure if the RotateTo function actually works as intended, but I’m using it and I’m assuming that it’s a drawing problem for now.
#####	BXDExtensions
Provides extension functions for BXD types. This is where the Convert function for vectors and quaternions is. In addition, there are functions for collecting indices or vertices.
#####	MeshUtilities
As the name suggests, this is mostly just a static set of functions for manipulating meshes and getting information from them. All of these should be properly documented

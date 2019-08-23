## Overview
The Synthesis Add-In for Fusion 360 allows users to export robot models that were created in Fusion to Synthesis. It consists of a few distinct parts. The Exporter class is the highest level class in the Fusion exporter. It manages the saving and loading of configuration data, as well as setting up the robot exporting process. Below the Exporter class are the AddIn and Data folders. The classes inside AddIn primarily manage the user interface. The Data folder contains the data structures used to define robots.

## Add-In
From a user's standpoint, the exporter only consists of three parts:
* The Synthesis workspace,
* The export configuration palette, and
* The sensor configuration palette

All of the User Interface is managed by the EUI (Exporter User Interface) class. The file FusionRobotExporter.cpp is responsible for handing the creation and destruction of the EUI. Other events are handled by the classes in the CustomHandlers files. These handlers are created and assigned by the EUI.

## Data
Most of the classes in the exporter are focused on the representation of robots. These classes exist under the "Data" folder. The classes are divided into two namespaces: BXDA and BXDJ. BXDA classes relate to ".bxda" files (meshes), and BXDJ classes relate to ".bxdj" files (robot skeleton).

### BXDJ
When a robot is being exported, it is broken into RigidNodes, or groups of connected parts. Each RigidNode has it's own mesh. RigidNodes are connected via joints. A RigidNode can have one parent joint (unless it is the root, in which case it has no parent), and many child joints. Joints define the kind of motion that is possible between two RigidNodes, as well as any limits on that motion.

Right now, the only type of sensors possible are JointSensors, or sensors that collect data relative to a joint, such as encoders or limit switches. This is because sensors are stored by joints, not RigidNodes.

A joint may be driven by a driver, such as a motor. Drivers may also contain components. The only components currently implemented are the classes Wheel and Pneumatic.

Joints, drivers, and components are read from and saved into a ConfigData object. ConfigData can be written to JSON text, through its inheritance of the CustomJSONObject class. Drivers and components also inherit from CustomJSONObject. When exporting, the tree of RigidNodes (known as the robot's skeleton), is written to an XML file ("skeleton.bxdj") via the XmlWriter class. Defined in the XmlWriter.h file is also the abstract XmlWritable class. Classes derived from XmlWritable can define a custom method of writing their data.

### BXDA
Meshes can contain SubMeshes. SubMeshes manage vectors of vertices and surfaces. Surfaces specify a material (color, specular, etc.) and contain a vector of instances of the Triangle class. A Triangle object has three indices specifying which vertices in the SubMesh are associated with each point of the triangle. A vertex has a location and a normal, both of which are Vector3's.

Meshes are generated using the Fusion API, which also provides physics data for each occurrence of a component in Fusion. Physics information is summarized by a Physics object, which is stored by a Mesh object.

BXDA classes are written to binary ".bxda" files. The BinaryWriter class manages the writing of such binary data. Similar to the abstract XmlWritable class, there is also a BinaryWritable class. Classes derived from BinaryWritable can define a custom method of writing their data.

## Autodesk Fusion 360 API Documentation	
*  [Documentation](https://help.autodesk.com/view/fusion360/ENU/?guid=GUID-7B5A90C8-E94C-48DA-B16B-430729B734DC)	
*  [Object Model](https://help.autodesk.com/cloudhelp/ENU/Fusion-360-API/images/Fusion.pdf)

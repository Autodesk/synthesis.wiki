This is the homepage for the **Unity** component of the **Synthesis Robot Simulator**. Here you can find info about the classes and methods used in this project, as well as information on setting up and building the project.

It's recommended that if you're looking for information on how this project works, that you start with the entry on [Init.cs](Init) as it the most important class and contains the the key control loops for the program.
###Quick Links

|Link|Description|
|---|---|
|[About the Unity project](About)|The purpose of the unity project|
|[Setup Guide](Setup)| How to set Unity up and build the project |
|[Technical Documentation](Technical-Documentation)|Detailed info about the control flow, methods, and architecture of the unity project|
|[Wiki Format](Wiki-Format)|The format for how to document and contribute to this wiki
***
## Quick Class List
* **Very Important Classes**
  * **[Init.cs](Init)** -- Contains the main GUI and Physics update loops, as well as the entry points for loading functions
  * **[DriveJoints.cs](DriveJoints)** -- This is where control inputs are translated into actual joint movements
  * **[UnityRigidNode](UnityRigidNode)** -- This is a set of classes that encapsulates taking information imported from            inventor and creating unity objects/setting up joints.
  * **[UnityPacket.cs](UnityPacket)** -- This is where all server communication with the robot code is done.
<br><br>
* **GUI Related**
  * **[DialogWindow.cs](https://git.autodesk.com/BXD/Aardvark-Unity/wiki/DialogWindow)** -- For displaying a window with buttons for user to interact with
  * **[GUIController.cs](GUIController)** -- For handling all the GUI windows and rendering the menu
  * **[OverlayWindow.cs](OverlayWindow)** -- The base class for [DialogWindow](DialogWindow) and [TextWindow](TextWindow)
  * **[TextWindow.cs](TextWindow)** -- For displaying a window with text and buttons for the user to interact with
  * **[UserMessageManager.cs](UserMessageManager)** -- Handles displaying messages at the bottom of the screen for the user
  * **[FileBrowser.cs](File-Browser)** -- Handles looking through file directories for loading playing field and robot
<br><br>
* **Field Related**
  * [UnityFieldDefinition.cs](Unity-Field-Definition)
<br><br>
* **Unity Rigid Node** 
  * [URN_Common.cs](UnityRigidNode#URN_Common)
  * [URN_Joint.cs] (UnityRigidNode#URN_Joint)
  * [URN_Mesh.cs](UnityRigidNode#URN_Mesh)
  * [URN_Wheel.cs](UnityRigidNode#URN_Wheel)
<br><br>
* **Utility Classes**
  * [BXDExtensions.cs](BXDExtensions)
  * [MathfExtensions.cs](MathfExtensions)
  * [Extensions.cs](Extensions)
  * [Controls.cs](Controls)
<br><br>
* **Custom Physics/Control Scripts**
 * [BetterWheelCollider.cs](BetterWheelCollider)
 * [ElevatorScript.cs](ElevatorScript)
 * [DynamicCamera.cs](DynamicCamera)

* **Misc**
  * [AuxFunctions.cs](auxFunctions)

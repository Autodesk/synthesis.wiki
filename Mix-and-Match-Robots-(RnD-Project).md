Mix and Match, or "QuickSwap", will allow the user to quickly choose from pre-configured robot parts such as wheels, drive bases and manipulators within the simulator. 

Quick Swap Mode can be started from the main menu. Users select parts, and the QuickSwap scene is initialized. 

Code for QuickSwap is found in several scripts:
1. QuickSwapMode.cs has the majority of the functions for part selection and robot loading.

2. RNJoint.cs  
    `public void CreateManipulatorJoint()` Creates node_0 of a manipulator for QuickSwap mode. Node_0 is used to attach the manipulator to the robot.

3. MainState.cs  
`if (QuickSwapMode.hasManipulator)`
        `{`
            `Debug.Log(LoadManipulator(PlayerPrefs.GetString("simSelectedManipulator")) ? "Load manipulator success" : "Load manipulator failed");`
        `}` Loads a manipulator if one is selected.  

`if(QuickSwapMode.hasManipulator) DriveJoints.UpdateAllMotors(manipulatorNode, packet.dio, QuickSwapMode.GetMecanum());`
Updates the motors associated with the a manipulator. 
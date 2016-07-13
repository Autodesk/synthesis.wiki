<a name="top"></a>
**Init.cs** is a Unity script that contains the main GUI and Physics update loops, as well as the entry points for loading functions.

* [Init]()
  1. [StatsWindows()](#StatsWindow)
  2. [HelpWindow()](#HelpWindow)
  3. [ShowOrient()](#ShowOrient)
  4. [HideGuiSidebar()](#HideGuiSidebar)
  5. [ShowGuiSidebar()](#ShowGuiSidebar)
  6. [onGUI()](#onGUI)
  7. [resetRobot()](#resetRobot)
  8. [TryLoadRobot()](#TryLoadRobot)
  9. [TryLoadField()](#TryLoadField)
 10. [Start()](#Start)
 11. [OnEnable()](#OnEnable)
 12. [OnDisable()](#OnDisable)
 13. [Update()](#Update)
 14. [FixedUpdate()](#FixedUpdate)

Init
---
The class Init is the class attached to the main GameObject which serves as the main class of Synthesis.
                            
<a name = "StatsWindow()"></a>
#####```public void``` StatsWindow()
Draws the stats windows to the GUI.
  * Parameters:
    * ```WindowID``` "Integer": A number to identify the specific instance of the window being drawn.
  * Step-By-Step:
    * It creates the labels and their values, then puts them into a window.
        -Stats include: speed, acceleration, angular velocity, and weight.
        - Motion stats are displayed in metric and standard, weight is only in pounds, time is in seconds.
    * Displays a timer that can be started, stopped, and reset.
        - Button switches between saying "Stop" and "Start" depending on its current state.

Used in [onGUI()](#onGUI)

<a name = "HelpWindow()"></a>
#####```public void``` HelpWindow()
Draws the Help window to the GUI.
  * Parameters:
    * ```WindowID``` "Integer": A number to identify the specific instance of the window being drawn.
  * Step-By-Step:
    * Defines the window dimensions.
    * It creates the labels and their values, then puts them into a window.

Used in [onGUI()](#onGUI)

<a name = "showOrient)"></a>
#####```public void``` showOrient()
Draws the Help window to the GUI.
  * Step-By-Step:
    * Creates the buttons and labels for the orientation window.
    * Creates the windows and add the buttons and lebels to it.
    * Changes the robots rotation based on input from the GUI buttons.
        - Robots rotation can be changed 45 degrees at a time along 2 axes.
        - Orientation can be saved to a variable to be reset to later
        - Reset orientation back to default zero position.

Used in [onGUI()](#onGUI)

<a name = "HideGuiSidebar)"></a>
#####```public void``` HideGuiSidebar()
Hides the side menu.
  * Step-By-Step:
    * Sets side bar to inactive.
    * Allows camera to move.

Used in [onGUI()](#onGUI)

<a name = "ShowGuiSidebar)"></a>
#####```public void``` ShowGuiSidebar()
Shows the side menu.
  * Step-By-Step:
    * Prevents camera from moving.
    * Sets side menu to active.

Used in [onGUI()](#onGUI)

<a name = "OnGUI)"></a>
#####```public void``` OnGUI()
Draws side bar menu and contains all other buttons and windows. All GUI elements are drawn from here.
  * Step-By-Step:
    * Draws stats window if set to active
    * Draws help window if set to active.
    * If the menu is null it draws the menu bar.
    * Draws Load Robot button with file browser window.
    * Draws Reset Robot button. 
    * Calls ShowOrient to draw Orient Robot button.
    * Draws Switch View Button with selection window.
    * Draws Quit Simulation Button.
    * Closes menu if the mouse is clicked off of the menu panel.
    * If there is no field it pulls up a  FileBrowser to select one.
    * Closes help window when clicked away from.
    * Loads the field if it hasn't been loaded yet.
    * Draws a button in upper left corner to open the menu.
    *  Closes GUI menus when Escape is pressed.
    * Renders the GUI.

<a name = "resetRobot()"></a>
#####```public void``` resetRobot()
Resets the robot back to its original spawn location and position.
  * Step-By-Step:
    * Checks if there is a robot loaded to be reset.
    * Makes lists for wheels and wheel colliders.
    * Sets the robots position back to ```Vectro3.zero``` and rotation to       ```Quaternion.identity```.
    * Gets a list of all ```RigidNode_Base```s in the robot.
    * Resets all nodes to their default positions and adds rigidbody components and wheel colliders to their lists.
    * Sets wheels to not be mecanum.
    * Orients wheel colliders to default positions.
    * Checks if wheels were exported as mecanum, omni or normal.
    * If wheels are mecanum it sets the wheel data so they act correctly.
    * Destroys all tote game pieces on the field.

Used in [onGUI()](#onGUI)

<a name = "TryLoadRobot()"></a>
#####```public void``` TryLoadRobot()
Loads an exported robot from file.
  * Step-By-Step:
    * If there is a robot currently loaded it destroys it.
    * Gets the file path from the File Browser
    * If the file path returned isn't null and the skeleton is, then the robot will be loaded.
    * A list is made of the mesh colliders for the new robot.
    * Calls [resetRobot()](#resetRobot)
    * ```activeRobot``` is set to a new GameObject called "Robot"

Used in [Update()](#Update)

<a name = "TryLoadField()"></a>
#####```public void``` TryLoadField()
Loads an exported field from file.
  * Step-By-Step:
    * Gets the file path from the file browser
    * Loads it into an ```activeField``` object

Used in [Update()](#Update)

<a name = "Start()"></a>
#####```public void``` Start()
Initializes all the scene objects and materials and sets some physics properties for the physics engine
  * Step-By-Step:
    * Loads the help button image (the question mark on the button)
    * Sets the strength and direction of gravity, physics solver frequency and minimum penetration for penalty
    * Initializes the light object and sets some properties
    * Loads the chute material for chutes in the 2015 field
    * Initializes the totes list to contain them
    * Sets the default file path for loading the fields and robots

Used in Init after [Init()](#Init) behind the scenes

<a name = "OnEnable()"></a>
#####```public void``` OnEnable()
Starts the robot input when enabled
  * Step-By-Step:
    * Starts the udp packet stream for input

<a name = "OnDisable()"></a>
#####```public void``` OnDisable()
Stops robot input when disabled.
  * Step-By-Step:
    * Stops the udp packet stream for input

<a name = "Update()"></a>
#####```public void``` Update()
Handles loading the field and robot and responding to some keyboard events
  * Step-By-Step:
    * If mainNode is null, find the main node for orienting and stats calculation
    * Calls [TryLoadRobot()](#TryLoadRobot) if new file path selected
    * Calls [TryLoadField()](#TryLoadField) if new file path selected once
    * Depending on what keys are pressed, resets robot or shows/hides the stats window

<a name = "FixedUpdate()"></a>
#####```public void``` FixedUpdate()
Updates the joints, stats calculations and writing back udp packet data for sensors
  * Step-By-Step:
    * Gets the latest udp packet for processing
    * Update all the joints like DriveJoints and SolenoidJoints
    * Writes and sends a udp packet containing sensor data
    * Calculates some stats for the stats window
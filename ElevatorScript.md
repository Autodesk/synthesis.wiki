<a name="top"></a>
**ElevatorScript** is a Unity script that handles the physics and controlling of elevators and lifts.

* [ElevatorScript]()
  1. [Start](Start)
  2. [Update](Update)

ElevatorScript
---                       
<a name = "Start"></a>
#####```void``` Start()
Sets the rigidbody of the elevator node to be affected by gravity.


<a name = "Update"></a>
#####```void``` Update()
Runs every step to apply force to the elevator/lift mechanism.
  * Step-By-Step:
    * Sets the force direction upward.
    * Sets the force to be applied to a Vector3 based on the force direction, the current torque set by the controls, and a force multiplier constant.
    * For loop iterates through all the children of the node object to apply force.
         * Retrieves the rigidbody of the child.
         * If the rigidbody has a configurable joint that is connected to the main body, then
               * Make it so that it is not affected by gravity
               * Set the drag to the force multiplier constant.
               * Apply the force based on the force vector3, gravity, and the stage offset variable created earlier.
    * Applies the same force to the main rigid node.
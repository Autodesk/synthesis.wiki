<a name="top"></a>
**DriveJoints.cs** is a Unity script meant to hold motor and solenoid initiation/update functions. In other words, its there to hold functions that make the imported robot move (based on data received via packets).

* [InputStatePacket]()
* [DriveJoints]()
  1. [GetAngleBetweenChildAndParent()](#GetAngleBetweenChildAndParent)
  2. [GetLinearPositionRelativeToParent()](#GetLinearPositionRelativeToParent)
  3. [RotateWheel45()](#RotateWheel45)
  4. [SetSolenoid()](#SetSolenoid)
  5. [UpdateAllMotors()](#UpdateAllMotors)
  6. [UpdateSolenoids()](#UpdateSolenoids)

InputStatePacket
---
The class InputStatePacket serves as a data structure for data destined to be sent to our spoofed WPI server.

DriveJoints
--
A class meant to hold all of the functions responsible for powering motors and pistons. 

***
                            
<a name = "GetAngleBetweenChildAndParent"></a>
#####```public static float``` GetAngleBetweenChildAndParent()
Gets the angle between the two up vectors of a child node and its parent.
  * Paremeters:
    * ```UnityRigidNode``` "node": the child node.
  * Step-By-Step:
    * It defines the parent, finds the dot product of the child and parent's up Vectors, divides that by the magnitude of the two up Vectors (multiplied together), and takes the inverse cosine of it all. Lookup Dot product if you want to know how and why this works.

Used in [UpdateAllMotors()](#UpdateAllMotors), [FixedUpdate()](Init#FixedUpdate)

***

<a name = "GetLinearPositionRelativeToParent"></a>
#####```public static float``` GetLinearPositionRelativeToParent() 
Gets the linear position of a node relative to the directional axis of its parent. It is primarily used for pistons.
* Parameters:
    * ```UnityRigidNode``` "baseNode": the child node, whose position along the parent axis we need to find.
* Step-By-Step:
    * The first thing we do is find the base direction of the child node, multiply it by its rotation , and normalize it. The result, in our case, is the linear axis of movement of a piston (relative to the parent).
    * We then find the difference between the world positions of the child node and the parent node (a Vector3 that indicates how far apart they are).
    * We then find the dot product of the difference and the base direction, thus, giving us the magnitude of the difference along the base direction, or the linear position of the child node relative to the parent.

Used in [UpdateSolenoids()](#UpdateSolenoids)

***

<a name = "RotateWheel45"></a>
#####```public static void``` RotateWheel45() 
Rotate a set of wheels 45 degrees clockwise
  * Parameters:
    * ```List<UnityRigidNode>``` "wheels": A list of UnityRigidNodes that contain the wheels we need to rotate. Will probably be changed.
  * Step-By-Step:
    * Cycles through each wheel and uses the transform.Rotate function to rotate the wheel so that it's x axis is at a 45 degree angle (to be used when imitating mecanum wheels). We had to use a y value of -315 instead of a positive 45 because of Unity (see what happens if you try otherwise).

Currently [unused](sadface)

***

<a name = "SetSolenoid"></a>
#####```public static void``` SetSolenoid() 
Toggles the pneumatic bumper (attached to the given UnityRigidNode).
* Prameters:
  * ```UnityRigidNode``` node: the UnityRigidNode the bumper is attatched to.
  * ```bool``` forward: indicates whether the solenoid should be set to forward or reverse.
* Step-By-Step:
  * The first thing this function does is calculate the acceleration of the piston given the maximum force the piston can apply.
  * Under normal circumstances, this data is stored in the configurable joint attatched to the node, but in the case that it isn't, it calculates a default force and uses that instead (and throws an exception in the process).
  * Let me cover Vector calculus first:
  * It then uses that acceleration value to calculate the velocity the piston would have gained since the last frame by multiplying it by deltaTime (the time since the last frame).
  * In addition to that, it calculates the magnitude of the current velocity of the piston relative to the axis of rotation (a.k.a: how fast the piston is going along the rotational axis) using a dot product, and adds it to the velocity we calculated previously.
  * I will note that the result of the dot product calculation mentioned above is inverted, so we have to negate the sign of it.
  * Lastly. it sets the target velocity of the configurable joint attached to the node to the total velocity we calculated in the previous steps, thus simulating a piston's function.

Used in [UpdateSolenoids()](#UpdateSolenoids)

***

<a name = "UpdateAllMotors"></a>
#####```public static void``` UpdateAllMotors() 
cycles through all of the PWM values in a given DIO module and sets each motor corresponding to a pwm port to a given value.
  * Parameters:
    * ```RigidNode_Base``` "skeleton": the base RigidNode that contains all of other RigidNode_Bases in the robot skeleton.
    * ```UnitPacket.OutputStatePacket.DIOModule[]``` "dioModules": a DIO module (a data structure defined in unityPacket) which the PWM data we need.
  * Step-By-Step:
    * Firstly, we grab the pwm values we need from the DIO module, which are stored as an array of floats.
    * We then create a list of all RigidNode_Bases in the robot skeleton.
    * Now, we begin cycling through the array of PWM values.
       * For every index of the pwm array (the index of the array corresponds to a pwm port), we will also cycle through the robot skeleton.
           * We will check to make sure that the node that we are checking at each iteration of the skeleton loop has a joint driver before proceeding.
            * If it has a joint driver, we will then check to seek what kind of joint driver it is. There are three possible outcomes at the moment.
               1.  If the joint is a wheel and its portA matches the index of the current iteration, we want to calculate the the motor and brake torque that the motor should be applying to the wheel using the given pwm signal value and some data from a Vex CIM motor datasheet.
                 * Essentially, if the joint is a wheel and it has the same port that the main loop is looking for, it will be set to the specified speed.
                2. If it is not a wheel, but joint's portA matches the index of the current item in the packet loop, it is still a rotational motor, so we still need to calculate the force (and maximum velocity) we need to give the rotational motor.
                    1. If the unity joint attached to the motor is a configurable joint, we will need to give give it the proper force and velocity values.
                      * In addition, we will check to see if the mechanism attatched to the joint is within 5% of its limit.
                      * If it is, it will be stopped from traveling any farther toward the limit it approached (this is done because the object being rotated wiggles quite a bit if allowed to slam against its limit at high speed).
                      * It will be allowed, however, to move back away from that limit freely.
                      * Note that transform.up.x will be negative when near the upper limit, and positive when near the lower limit.
                    2. If the joint attatched to the node is not a configurable joint, however, we check to see if it is a configurable joint (which we use for most kinds of rotational joints because they aren't soft limits, that is, they are much less likely to spring from their positions).
                      * If it is, then we need to again apply the motor force and velocity values (and get rid of freespin because CIM motors don't do that).
                      * We will again need to check if its within 5% of its limit and limit the motion of the joint accordingly.
                3. If 1 and 2 are not true, however, there is a motor without a joint (that
s a problem).

***
<a name="UpdateSolenoids"></a>
#####```public static void``` UpdateSolenoids() 
cycles through the packet and actuates all solenoids accordingly.
* Parameters:
    * "skeleton": the RigidNode robot skeleton
    * "solenoidModules": the data structure that contains the packet we need.
* Step-By-Step (brace yourself, this is a long one):
   * At first, we need to grab the packet (a byte) from the data structure.
   * Then, we put each RigidNode of the robot skeleton into a list, cycle through it, and convert each RigidNode_Base into a UnityRigidNode at each iteration.
   * We then check to see if the RigidNode contains a configurable joint that acts like a solenoid.
   * If it is, we will also compare the solenoid port values against those in the packet (using bitwise operators) to see if that solenoid should be set to forward or reverse. Here is the long explanation (examine the code as you read this, and **feel free to skip this if you know how bitwise operators work** in this case):
       * The "1 << subBase.GetSkeletalJoint().cDriver.portA" does the following:
            * It gets the port numbers for solenoid A (and subtracts 1 from it so that the solenoid port is base 0 instead of base 0)
            * And then it uses bitwise operators to create a byte
            * It does this by shifting the integer 1 over to the left by the value of port A.
            * Heres an example of the bitwise lefshift operators in use: "1 << 5" will result in 100000.
            * So in our case, if port = 3, 
                * "1 << subBase.GetSkeletalJoint().cDriver.portA - 1" 
                * = "1 << 3 - 1"
                * = "1 << 2"
                * = 100  --- which is also a bit 
            * Now that is has that information, it compares that byte to the packet the function recieves using the & operator
            * Here is how the & operator works:
                * "The bitwise AND operator (&) compares each bit of the first operand to the corresponding bit of the second operand. If both bits are 1, the corresponding result bit is set to 1. Otherwise, the corresponding result bit is set to 0." - msdn.microsoft.com
                * So if the bit of the first operand is	"1111"
                * And the bit of the second operand is	"1010"
                * The resulting bit will be:		"1010"
                * It compares the data in each bit, and if they both match (in our case, if they both are 1) at the given position, the resulting byte will have a 1 at the given position. If they don't match however, the result at the given will be 0.
            * So in our case, if the byte at solenoid port 0 (the first bit) has a value of 1 in our packet, and our code is checking to see if port 1 is open, the following operation is executed: "00000001 & 00000001".
            * This will result in a byte value of "00000001".
            * This would indicate that the solenoid port we checked for with the bitwise "&" operator is open.
    * Now, if port A is open (stateA > 0), the solneoid will be set to forward.
    * If port B is open, then the solenoid will be in reverse.
    * Now we will check to see if the piston has reached any of its limit.
    * If the piston is within 3% of its limit, it needs to be stopped from heading toward its limit any further (again, so it does not slam against the limit and wobble awkwardly).

***

[Back to top ↑](#top)
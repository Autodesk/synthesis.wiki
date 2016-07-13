**UnityRigidNode**
This class is the object model which interfaces Unity with SimulatorAPI.dll.
    
* [URN_Common.cs](#URN_Common)
  1. [CreateTransform()](#CreateTransform)
* [URN_Joint.cs](#URN_Joint)
  3. [AngularLimit()](#AngularLimit)
  4. [LinearLimit()](#LinearLimit)
  5. [SetXDrives()](#SetXDrives)
  6. [CreateJoint()](#CreateJoint)
  7. [ConfigureJointInternal()](#ConfigureJointInternal)
* [URN_Wheel.cs](#URN_Wheel)
  9. [CreateWheel](#CreateWheel)
 10. [OrientWheelNormals](#OrientWheelNormals)
* [URN_Mesh.cs](#URN_Mesh)
 12. [CreateMesh](#CreateMesh)


<a name="URN_Common"></a>
## URN_Common

**URN_Common.cs** contains the create method of the UnityRigidNode class.

<a name = "CreateTransform"></a>
#####```public void``` CreateTransform()
Creates the Unity GameObject associated with the current node.
   * Parameters:
      * ```Transform``` "root": This is the parent transform where all node objects are placed.
   * Step-By-Step:
      * A new game object is created.
      * This is then assigned to the root parameter as its child
      * All transforms are placed at the (0,0,0) point in the game's world space as a starting point.
  

<a name="URN_Joint"></a>
## URN_Joint

**URN_Joint.cs** contains the joint-initialization methods of the UnityRigidNode class.

<a name = "AngularLimit"></a>
#####```private static void``` AngularLimit()
Converts the imported file's limit information (Inventor-based) to the modular system that Unity uses.
  * Parameters:
    * ```Joint``` "joint": The joint to configure the angular limit of.
    * ```float``` "currentAngle": The starting/current angle of the joint. It isn't used currently as the code assumes it is precentered.
    * ```float``` "low Limit": The lower angular limit in degrees.
    * ```float``` "high Limit": The higher angular limit in degrees.
  * Step-By-Step:
    * Sets the low and high limits to half of the difference between the low and high limit.
    * If the joint is a configurable joint, then
        * Typecasts the joint to a ConfigurableJoint.
        * If the difference in limits is greater than 360 degrees, then set the angular x motion to be completely free.
        * Otherwise, create two new soft joint limits equal to the low and high limit values and set the low and high angular limits of the configurable joint to them.
    * If the joint is a hinge joint, then
        * Typecasts the joint to a HingeJoint.
        * Set the minimum and maximum limits of the hinge joint to the low and high limit values.
  

<a name = "LinearLimit"></a>
#####```private static void``` LinearLimit()
Configures the linear limit for this node's joint according to the given values.
  * Parameters:
     * ```Joint``` "joint": The joint to configure the angular limit of.
     * ```float``` "currentAngle": The starting/current angle of the joint. It isn't used currently as the code assumes it is precentered.
    * ```float``` "low Limit": The lower angular limit in degrees.
    * ```float``` "high Limit": The higher angular limit in degrees.
  * Step-By-Step:
     * Sets a center value to the half of the difference between the minimum and maximum position.
     * Creates a new soft joint limit and set the properties to prevent any shaking and twitching from the joint when it hits the limit.
     * If the joint is a configurable joint, then set its linear limit to the soft joint limit.
  

<a name = "SetXDrives"></a>
#####```private void``` SetXDrives()
Configures the drivers/motors for this joint.
  * Step-By-Step:
     * If the node has a joint and driver,
        * and if the drive type is pneumatic, then
            * Create new Pneumatic Driver derived from the driver's existing information.
            * Checks if the driver actually exists or not
            * Create a constant for converting psi to n/mm2.
            * If the joint is a configurable joint, then it configures it.
        * and if the drive type is motorized, then
             * Checks whether it is a configurable or hinge joint, then configures it accordingly.
        * If it is a wheel, then it configures the proper settings for a wheel and disables the hinge joint motor.
  
 
<a name = "CreateJoint"></a>
#####```public void``` CreateJoint()
Creates the proper joint type for this node.
   * Step-By-Step: 
      * If the joint already exists or the skeletal joint to retrieve information from doesn't exist, end the method.
      * Configures the joint based on whether it is a wheel, cylindrical joint (hinges/arms), or linear joint (elevators).
      * Calls SetXDrives to configure the drivers for the newly created joint.
  

<a name = "ConfigureJointInternal"></a>
#####```private T``` ConfigureJointInternal<T>()
Returns a base configurable joint template which then can be customized as needed.
   * Parameters: 
      * ```Vector3``` "pos": The position of the configurable joint's anchor and connected anchor
      * ```Vector3``` "axis": The joint's normal of movement
      * ```Action<T>``` "jointType": This is the additional customization which can be specified while calling the function (in else, it is a delegate).
   * Step-By-Step: 
      * The node is given a rigidbody.
      * A joint is then stored in the "joint" variable
      * The joint is then given its position, anchor, and normal(which is normalized prior).
      * All forms of motion are set to Locked by default. This is altered through the delegate.
  

<a name="URN_Wheel"></a>
## URN_Wheel

**URN_Wheel.cs** contains the wheel-specific method of the UnityRigidNode class.

<a name = "CreateWheel"></a>
#####```private void``` CreateWheel()
Creates a WheelCollider for the current node when called.
   * Step-By-Step
      * If the wheel info doesn't exist, ends the method.
      * Creates a new game object to represent the wheel collider and configures its position and rotation.
      * Adds a capsule collider to the object and configures its radius, height, center, and direction.
      * Adds a wheel collider to the grandfather object.
      * Force cone friction to be used for the grandfather's rigidbody.
  

<a name = "OrientWheelNormals"></a>
#####```private void``` OrientWheelNormals()
Orients drive wheel normals so they face away from the center of mass.
   * Step-By-Step
      * Checks if the node is a wheel first.
      * Creates a Vector3 representing its center of mass in local coordinates.
      * Creates a rotational base joint from the skeletal joint data.
      * Negates the joint's axis if the angle between the joint's axis and the vector from the wheel to the center of mass is greater than 90 degrees.
  

<a name="URN_Mesh"></a>
## URN_Mesh

**URN_Mesh.cs** contains the functions that configure the meshes of the UnityRigidNodes.
  

<a name = "CreateMesh"></a>
#####```public bool``` CreateMesh()
Loads the mesh from the given filepath into this node's object.
  * Parameters:
     * ```string``` "filepath": The filepath of the mesh to load in.
  * Step-By-Step:
     * Retrieves the custom file format mesh from the filepath. Returns false if it doesn't match with the UnityRigidNode.
     * Creates all submesh objects.
     * Creates all subcollider objects.
     * Configures the rigid body of the node based on the mesh data.
     * Frees the mesh data
     * Returns true if the end of the code was reached.

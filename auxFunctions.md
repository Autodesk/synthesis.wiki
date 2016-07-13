<a name="top"></a>
**auxFunctions.cs** is a file that contains auxiliary functions that don't have a good location elsewhere or are general use. During development cycles some functions are put here temporarily before a final place is decided upon. 

*[auxFunctions]()
  1. [HandleMesh()](#HandleMesh)
  2. [ReadMeshSet()](#ReadMeshSet)
  3. [OrientRobot()](#OrientRobot)
  4. [rightRobot()](#rightRobot)
  5. [IgnoreCollisionDetection()](#IgnoreCollisionDetection)
  6. [TotalCenterOfMass()](#TotalCenterOfMass)
  7. [MouseInWindow()](#MouseInWindow)

auxFunctions
---
This class contains functions that help other classes and scripts

<a name="HandleMesh"></a>
#####```public delegate void``` HandleMesh(int id, BXDAMesh.BXDASubMesh subMesh, Mesh, mesh)
Deals with the mesh of the robot as its created

<a name="ReadMeshSet></a>
#####```public static void``` ReadMeshSet(List<BXDAMesh.BXDASubMesh> meshes, HandleMesh handleMesh)
Deals with the mesh as the robot is created

<a name="OrientRobot"></a>
#####```public static void``` OrientRobot() 
This function rotates the robot (taken in as a _Transform_) so that it is always oriented parallel to the ground. Returns void.

 * Parameters:
  * ```Transform``` robot: A reference to the robot transform object.
  * ```List<WheelCollider>``` wheelcolliders: A list containing references to the robot's WheelColliders used to determine the robot's orientation.



 * Step by step:
  * The part of the function below is used to find the plane the robot's wheels lie on using a cross product. A and b are vectors connecting two wheels. If a dot b = |a| |b| then the vectors are parallel and their cross product is not useful for finding a normal vector.
```c#
Vector3 a = wheels [0] - wheels [1];
Vector3 b = wheels [0] - wheels [1];
for(int i = 2; Mathf.Abs(Vector3.Dot(a,b)-(a.magnitude*b.magnitude)) < .1f && i < wheels.Count; i++)
{ 
    b = wheels[0] - wheels[i];
}
Vector3 norm = Vector3.Cross(a,b).normalized;
```
  * When it finds a suitable normal vector it calculates a quaternion rotation from this vector to the vector normal to the ground and multiplies the whole robot by this quaternion. The robot is now oriented parallel to the ground.
```c#
q.SetFromToRotation (norm, Vector3.up);
robot.localRotation *= q;	
```
  * This function is necessary because depending on how the robot is modeled in Inventor, it could spawn upside down or skewed in Unity. OrientRobot() normalizes this so all robots spawn upright.

 * Used in: [Init.cs](https://git.autodesk.com/searsa/Aardvark-Unity/wiki/Init)

<a name="rightRobot"></a>
#####```public static Boolean``` rightRobot(List<GameObject> wheelcolliders, Transform parent)
Adds wheels to the robot and sets them up

<a name="IgnoreCollisionDetection"></a>
#####```public static void``` IgnoreCollisionDetection(List<Collider> meshColliders)
Debug method for collision

<a name="TotalCenterOfMass"></a>
#####```public static Vector3``` TotalCenterOfMass(GameObject gameObj)
Returns total center of mass for all children for the object put in

<a name="ReadMeshSet></a>
#####```public static void``` ReadMeshSet(List<BXDAMesh.BXDASubMesh> meshes, HandleMesh handleMesh)
Deals with the mesh as the robot is created
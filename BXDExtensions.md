<a name="top"></a>
**BXDExtensions.cs** is a Unity script that contains several methods that interface with the SimulatorAPI.

* [BXDExtensions]()
  1. [GetDriverMeta<T>()](#GetDriverMeta)
  2. [HasDriverMeta<T>()](#HasDriverMeta)
  3. [AsV3()](#AsV3)
  4. [AsBV3()](#AsBV3)
  5. [AsMaterial()](#AsMaterial)

BXDExtensions
---                       
<a name = "GetDriverMeta"></a>
#####```public static T``` GetDriverMeta<T>()
Returns the joint driver within a node.
  * Parameters:
    * ```RigidNode_Base``` "node": The node base that you want to retrieve the joint driver from.
  * Step-By-Step:
    * If the node, the skeletal joint data, and the cDriver are not null, then return the joint driver.

<a name = "HasDriverMeta"></a>
#####```public static bool``` HasDriverMeta<T>()
Returns whether or not there is a joint driver within a node.
  * Parameters:
    * ```RigidNode_Base``` "node": The node base that you want to check.
  * Step-By-Step:
    * Returns a boolean that states whether or not there is a joint driver with the node.

<a name = "AsV3"></a>
#####```public static Vector3``` AsV3()
Converts BXDVector3 into Vector3
  * Parameters:
    * ```BXDVector3``` "v": The BXDVector3 variable you want to convert to a Vector3.
  * Step-By-Step:
    * Multiplies all x, y, and z components of the BXDVector3 by 0.01 and returns that as a Vector3.

<a name = "AsB3"></a>
#####```public static BXDVector3``` AsB3()
Converts Vector3 into BXDVector3
  * Parameters:
    * ```Vector3``` "v":The Vector3 variable you want to convert to a BXDVector3.
  * Step-By-Step:
    * Divides all x, y, and z components of the Vector3 by 0.01 and returns that as a BXDVector3.

<a name = "AsMaterial"></a>
#####```public static Material``` AsMaterial()
Returns a material component based on values of the BXDASurface.
  * Parameters:
    * ```BXDAMesh.BXDASurface``` "surf":The BXDASurface you want to retrieve the color/material values from.
  * Step-By-Step:
    * Creates uint val and sets it to the surf's color if it has one. Otherwise, set it to the color value of white.
    * Creates a color variable based on the the value from the surface's color.
    * Sets the color's alpha to the transparency/translucency value of the surface if it isn't 0. If it is 0, then set it to 1 (fully opaque).
    * Creates a new material object with a shader based on the alpha and specular value of the surface.
    * Sets the color of the new material to the color variable made earlier.
    * If the material is specular, then set the specific traits of the material accordingly.
    * Return the resulting material.
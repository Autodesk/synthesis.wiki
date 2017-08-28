<a name="top"></a>
**DynamicCamera.cs** is a Unity script that handles all the camera in-simulation

* [DynamicCamera]()
   2. [CameraState](#CameraState)
      3. [Init()](#InitCS)
      4. [Update()](#UpdateCS)
      5. [End()](#EndCS)
      6. [Start()](#StartCS)
      7. [LateUpdate()](#LateUpdateCS)
      8. [SwitchCameraState()](#SwitchCameraStateCS)
   9. [DriverStationState](#DriverStationState)
   10. [OrbitState](#OrbitState)
   11. [FreeroamState](#FreeroamState)
   12. [OverviewState](#OverviewState)
   13. [SateliteState](#SateliteState)
   14. [ConfigurationState](#ConfigurationState)

DynamicCamera
---
The class DynamicCamera is the class that manages the different views while in-simulation

<a name="CameraState"></a>
CameraState
---
The class CameraState is an abstract class used for making the different views in the simulation

<a name="InitCS"></a>
```public abstract void``` Init()
Initializes this instances

<a name="UpdateCS"></a>
```public abstract void``` Update()
Updates this instance

<a name="EndCS"></a>
```public abstract void``` End()
Ends this instance

<a name="StartCS"></a>
```void``` Start()
Starts this instance

<a name="LateUpdateCS"></a>
```void``` LateUpdate()
Updates this instance after all other Update functions are called

<a name="SwitchCameraStateCS"></a>
```public void``` SwitchCameraState(CameraState state)

<a name="DriverStationState"></a>
DriverStationState
---
The class DriverStationState manages the view from the DriversStation

```public``` DriverStationState(MonoBehavior mono, bool oppositeSide = false)
Initializes mono
  * Parameters
    * ```mono``` "MonoBehavior": A MonoBehavior that allows for unity functions to be called in this script
    * ```oppositeSide``` "bool": A boolean indicating if the camera should be placed at the opposite side of the field

```public override void``` Init()
Initializes this instance
  * Step-By-Step
    * Finds robot and sets location based on whether it is at the opposite side of the field

```public override void``` Update()
Updates this instance
  * Step-By-Step
    * Sets the rotation to follow the robot
    * Updates lateral transform if users press A/D key

```public override void``` End()
Ends this instance

<a name="OrbitState"></a>
OrbitState
---
The class OrbitState manages the view as the camera orbits the robot

```public``` OrbitState(MonoBehavior mono)
Initializes mono
  * Parameters
    * ```mono``` "MonoBehavior": A MonoBehavior that allows for unity functions to be called in this script

```public override void``` Init()
Initializes this instance
  * Step-By-Step
    * Finds robot and sets location based on that

```public override void``` Update()
Updates this instance
  * Step-By-Step
    * Sets rotation to follow robot as well as location

```public override void``` End()
Ends this instance
  * Step-By-Step
    * Finds robot

```Vector3``` rotateXZ(Vector3 vector, Vector3 origin, float theta, float mag)
Rotates the camera
  * Step-By-Step
    * Uses robot to find the direction of the robot and then find the direction using a normalized Vector3

<a name="FreeroamState"></a>
FreeroamState
---
The class FreeroamState manages the view as a first person camera moving around the scene

```public``` FreeRoamState(MonoBehavior mono)
Initializes mono
  * Parameters
    * ```mono``` "MonoBehavior": A MonoBehavior that allows for unity functions to be called in this script

```public override void``` Init()
Initializes this instance

```public override void``` Update()
Updates this instance
  * Step-By-Step
    * Checks for user input and then has actions performed (left mouse for rotation, WASD for position transform, scrollwheel for zoom)

```public override void``` End()
Ends this instance

<a name="OverviewState"></a>
Overview State
---
This state locates directly above the field and looks straight down on the field in order for robot positioning

```public``` OverviewState(MonoBehavior mono)
Initializes mono
  * Parameters
    * ```mono``` "MonoBehavior": A MonoBehavior that allows for unity functions to be called in this script

```public override void``` Init()
Initializes this instance
  * Step-By-Step
    * Finds origin of the field and sets location & rotation based on that

<a name="SateliteState"></a>
Satelite State
---
This state locates directly above the target and follows it

```public``` SateliteState(MonoBehavior mono)
Initializes mono
  * Parameters
    * ```mono``` "MonoBehavior": A MonoBehavior that allows for unity functions to be called in this script

```public override void``` Init()
Initializes this instance
  * Step-By-Step
    * Finds the robot and sets location & rotation look straight down based on that

```public override void``` Update()
Updates this instance
  * Step-By-Step
    * Updates the target vector to the position of the target object

<a name="ConfigurationState"></a>
Configuration State
---
This state is made for sensor/robot camera configuration, will focus a given target object or by default on the first robot node. It works basically the same as old orbit view but focus closer.

```public``` ConfigurationState(MonoBehavior mono, GameObject targetObject = null)
Initializes mono
  * Parameters
    * ```mono``` "MonoBehavior": A MonoBehavior that allows for unity functions to be called in this script
    * ```targetObject``` "GameObject":A game object that the camera will focus on

```public override void``` Update()
Updates this instance
  * Step-By-Step
    * Updates the target vector to the position of the target object
    * Checks for user input and then has actions performed (left mouse for rotation, WASD for position transform, right mouse for zoom)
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
      9. [EnableMoving()](#EnableMovingCS)
      10. [DisableMoving()](#DisableMovingCS)
   11. [DriverStationState](#DriverStationState)
      12. [DriverStationState()](#driverStationState)
      13. [Init()](#InitDSS)
      14. [Update()](#UpdateDSS)
      15. [End()](#EndDSS)
   16. [OrbitState](#OrbitState)
      17. [OrbitState()](#orbitState)
      18. [Init()](#InitOS)
      19. [Update()](#UpdateOS)
      20. [End()](#UpdateOS)
      21. [rotateXZ()](#rotateXZ)
   22. [FreeroamState](#FreeroamState)
      23. [FreeroamState()](#freeroamState)
      24. [Init()](#InitFS)
      25. [Update()](#UpdateFS)
      26. [End()](#EndFS)

#DynamicCamera
---
The class DynamicCamera is the class that manages the different views while in-simulation

<a name="CameraState"></a>
###CameraState
---
The class CameraState is an abstract class used for making the different views in the simulation

<a name="InitCS"></a>
#####```public abstract void``` Init()
Initializes this instances

<a name="UpdateCS"></a>
#####```public abstract void``` Update()
Updates this instance

<a name="EndCS"></a>
#####```public abstract void``` End()
Ends this instance

<a name="StartCS"></a>
#####```void``` Start()
Starts this instance

<a name="LateUpdateCS"></a>
#####```void``` LateUpdate()
Updates this instance after all other Update functions are called

<a name="SwitchCameraStateCS"></a>
#####```public void``` SwitchCameraState(CameraState state)
Enables the scrolling
  * Parameters
    * ```state``` "CameraState": A CameraState that controls which view the camera is in

<a name="EnableMovingCS"></a>
#####```public void``` EnableMoving()
Enables the scrolling

<a name="DisableMovingCS"></a>
#####```public void``` DisableMoving()
Disables the scrolling

<a name="DriverStationState"></a>
###DriverStationState
---
The class DriverStationState manages the view from the DriversStation

<a name="driverStationState"></a>
######```public``` DriverStationState(MonoBehavior mono)
Initializes mono
  * Parameters
    * ```mono``` "MonoBehavior": A MonoBehavior that allows for unity functions to be called in this script

<a name="InitDSS"></a>
#####```public override void``` Init()
Initializes this instance
  * Step-By-Step
    * Finds robot and sets location based on that

<a name="UpdateDSS"></a>
#####```public override void``` Update()
Updates this instance
  * Step-By-Step
    * Sets the rotation to follow the robot

<a name="EndDSS"></a>
#####```public override void``` End()
Ends this instance

<a name="OrbitState"></a>
###OrbitState
---
The class OrbitState manages the view as the camera orbits the robot

<a name="orbitState"></a>
######```public``` OrbitState(MonoBehavior mono)
Initializes mono
  * Parameters
    * ```mono``` "MonoBehavior": A MonoBehavior that allows for unity functions to be called in this script

<a name="InitOS"></a>
#####```public override void``` Init()
Initializes this instance
  * Step-By-Step
    * Finds robot and sets location based on that

<a name="UpdateOS"></a>
#####```public override void``` Update()
Updates this instance
  * Step-By-Step
    * Sets rotation to follow robot as well as location

<a name="EndOS"></a>
#####```public override void``` End()
Ends this instance
  * Step-By-Step
    * Finds robot

<a name="rotateXZ"></a>
#####```Vector3``` rotateXZ(Vector3 vector, Vector3 origin, float theta, float mag)
Rotates the camera
  * Step-By-Step
    * Uses robot to find the direction of the robot and then find the direction using a normalized Vector3

<a name="FreeroamState"></a>
###FreeroamState
---
The class FreeroamState manages the view as a first person camera moving around the scene

<a name="freeroamState"></a>
######```public``` FreeRoamState(MonoBehavior mono)
Initializes mono
  * Parameters
    * ```mono``` "MonoBehavior": A MonoBehavior that allows for unity functions to be called in this script

<a name="InitFS"></a>
#####```public override void``` Init()
Initializes this instance

<a name="UpdateFS"></a>
#####```public override void``` Update()
Updates this instance
  * Step-By-Step
    * Checks for user input and then has actions performed

<a name="EndFS"></a>
#####```public override void``` End()
Ends this instance
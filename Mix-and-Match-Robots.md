Mix and Match will allow the user to quickly choose from pre-configured robot parts such as wheels, drive bases and manipulators within the simulator. 

Mix And Match Mode can be started from the main menu. Users select parts, and the MixAndMatch scene is initialized. .  

### Adding More Part Options
Currently, the process for developers for adding new parts as options for QuickSwap is a hefty and not very efficient. This could be a potential area of improvement. (Making pre-fab(s) could help but it wouldn't eliminate this process.) To add a part:  
  
**In Unity**
1. In the heirarchy, expand MainMenu > MainCamera > SimTab > QuickSwapMode. Expand the panel you want to add the part to (WheelPanel, DriveBasePanel or ManipulatorPanel.)  
2. Copy and paste one of the parts already in that panel. That will copy all of the properties/scripts associated with a part such as the text label.  Rename the part in the Inspector. 
3. In Scene, make sure you have the QuickSwapMode object enabled. (Enabling the object will show the panel and all components on the panel.) Drag the new part to a suitable position on the panel. Re-arrange other parts as needed.  
4. Open the part in the inspector. Under "Button (Script)" change the int  parameter of the QuickSwapMode script to its index. For example the first part in a category will be indexed 0, the second will be 1, and the third will be 2.  
5. Under "Event Trigger (Script)" change the text in "Pointer Enter (BaseEventData)" to the label for the part. Leave the second text box under "Pointer Exit (BaseEventData)" blank.  
6. Find (or screenshot from Inventor) a picture to use as an icon for the part. Use Gimp or another editing software to remove the background from the image. I also suggest adding a white drop shadow to create a blurred edge effect. 
7. In the file explorer, copy your image into the Images assets folder of the Synthesis project. Usually in Documents\synthesis\engine\unity5\Assets\Resources\Images.
8. Go back to Unity. In the Project panel, the image should appear in the folder you copied it into. 
9. Click on the image. It may be funky and still have part or all of its background. In the Inspector, change the "Texture Type" to "Sprite (2D and UI)". Click the "Apply" Button. This should remove the background. 
10. In the Heirachy, select the part. Add an Image component by clicking "Add Component" and searching for "Image". Click the small circle on the right of the "Source Image" box. Select your image. (It should be in the Scene tab.)

**In the script**
1. Open the MixAndMatchMode.cs script. In the variables region, create a GameObject for your part. Ex: `private GameObject omniWheel'
2. In `FindAllGameObjects()`, add a line for finding the object of the part. Ex: `omniWheel = GameObject.Find("OmniWheel");`  
3. Also in `FindAllGameObjects()`, add your part to the list of part types. Make sure that the index of the part is the same index you entered in the "On Click()" of the "Button (Script)". Ex: `wheels = new List<GameObject> { tractionWheel, colsonWheel, omniWheel };` In this case, "omniWheel" is indexed as 2, so in Unity, it should also have the index of 2 entered. 
4. In the MaMGetters.cs script, in `GetDriveBase(int baseID)`, `GetManipulator(int manipulatorID)` or  `GetWheel (int wheelID)` add a case for the index of your part. Then, set it to return the File Path the CAD model for that part. I have all parts in a "MixandMatch" folder that can be downloaded by the user and placed in Documents.  
Example:  
`case 1:`    
`return (System.Environment.GetFolderPath(System.Environment.SpecialFolder.MyDocuments) + "\\MixAndMatch\\DriveBases\\MechDrive");`
5. For wheels, you will also want to add a case in GetWheelFriction(int wheelID), public float GetWheelMass(int wheelID), and public float GetWheelRadius(int wheelID). I found the values on the websites of vendors that sell the wheels, such as Andymark and Vex.
6. Go to MaMInfoText.cs. In `SetWheelInfoText(int wheel)`, `SetBaseInfoText(int driveBase)` or `SetManipulatorInfoText(int manipulator)`, add  a case for your part. Write the description of the part, which will show up in the Info Panel when that part is selected. 

### Presets
Presets allow users to save a configuration of a Wheel + Drive Base + Manipulator. The presets are saved in an XML file stored in persistent data so that it is saved even if the user closes the application and re-opens. There are several scripts associated with handling presets.  

XMLManager.cs  
Saves and loads MaMPreset objects between the XML file and the list, itemDB.xmlList. 

MaMPreset.cs  
Class for instantiating MaMPreset objects with WheelIndex, DriveBaseIndex, ManipulatorIndex, and Name properties. 

MaMPresetMono.cs  
Extends Monobehavior and Creates the GameObjects that are clones of the preset prefab. This is what the user sees and interacts with in the Mix and Match panel. This script is attached to the PresetPanel object in the MainMenu scene. If errors occur, make sure “Preset” is set to the PresetPrefab (open the Project tab, go to Assets > Resources > Prefabs). Make sure “Parent” is set to the Rect Transform of PresetPanel. 

MixAndMatchMode.cs  
There is a region called “Presets”. Robot.cs is responsible for loading all preset objects from the list, itemDB.xmlList. It also handles adding and deleting presets.

### How robots are loaded

### Scrolling

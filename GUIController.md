<a name="top"></a>
Container for all the GUI objects for the sidebar menu

* [GUIController](#GUIController)
  1. [GUIController()](#GUIController)
  2. [AddWindow()](#AddWindow)
  3. [AddAction()](#AddAction)
  4. [DoAction()](#DoAction)
  5. [Render()](#Render)
  6. [EscPressed()](#EscPressed)
  7. [ClickedInsideWindow()](#ClickedInsideWindow)
  8. [HideAllWindows()](#HideAllWindows)
  9. [GetSidebarWidth()](#GetSidebarWidth)

<a name="GUIController"></a>
GUIController
---
<a name="GUIController"></a>
#####```public``` GUIController()
Container for all the GUI objects for the menu
 * Parameters: None

 * Step by step:
  * Sets member variable ```recalcWidth``` to true

<a name="AddWindow"></a>
#####```public void``` AddWindow(string caption, OverlayWindow window, Action<object> onReturn)
Adds a GUI window to the GUIController that'll show up when activated
 * Parameters:
  * ```string``` caption: Name of window internally, used for referencing in [DoAction()](#DoAction)
  * ```OverlayWindow``` window: GUI window thats displayed when the menu button corresponding to it is activated
  * ```Action<object>``` onReturn: Callback function for when a button in the window has been activated

 * Step by step:
  * Adds the [OverlayWindow](#OverlayWindow) ```window``` object to the list of [OverlayWindow](#OverlayWindow) windows
  * Calls [DoAction](#DoAction) to create a GUI button on the menu
  * Adds ```onReturn```, a callback function, to the window

<a name="AddAction"></a>
#####```public void``` AddAction(string caption, Action act)
Adds a GUI button to the menu
 * Parameters:
  * ```string``` caption: Name of the action internally used for referencing in [DoAction()](#DoAciton)
  * ```Action``` act: The callback function to be called when the action is called

 * Step by step
  * Adds a new entry to the ```KeyValuePair<string, Action>``` list by appending to it.

<a name="DoAction"></a>
#####```public void``` DoAction(string caption)
Activates the action with the title the same as ```caption```
 * Parameters:
  * ```string``` caption: Name of the action to activate

 * Step by step:
  * Loops through the ```KeyValuePair<string, Action>``` list checking if the name is equal to the ```caption```, if so run the action paired with it

<a name="Render"></a>
#####```public void``` Render()
Renders the menu and any active GUI windows
 * Parameters: None

 * Step by step:
  * Responds to the Esc key being pressed to show/hide the menu, renders the menu if no GUI windows are active, loops through the ```windows``` list and calls their render function

<a name="EscPressed"></a>
#####```public void``` EscPressed()
Triggers an Esc key being pressed for the GUIController
 * Parameters: None

 * Step by step:
  * Sets the member variable ```fakeEscPressed``` to true for processing in [Render()](#Render)

<a name="ClickedInsideWindow"></a>
#####```public bool``` ClickedInsideWindow()
Checks if the current position is inside of any of the active GUI windows
 * Parameters: None

 * Step by step:
  * Gets the current x and y position of the mouse, converts it to the Unity's window placement coordinates
  * Loops through the ```windows``` list checking if the mouse x and y coordinates are inside any of the GUI window objects returning true
  * If after looped through all the GUI windows return false, since the mouse coordinates were not in any of them

<a name="HideAllWindows"></a>
#####```public void``` HideAllWindows()
Hides all the GUI windows
 * Parameters: None

 * Step by step:
  * Loop through the ```windows``` list, setting all of them to inactive

<a name="GetSidebarWidth"></a>
#####```public float``` GetSidebarWidth()
Returns the sidebar width of the menu
 * Parameter: None

 * Step by step:
  * Return the sidebar width of the menu

```c#
GUIController gui = new GUIController();
gui.addWindow("Exit", new DialogWindow("Exit?", "Yes", "No"), (object o) =>
{
    if((int) o == 0) // The number 'o' is equal is the option index that was was returned
        // Exit
});
```

Used in [Init]()

***
  
[Back to top ↑](#top)
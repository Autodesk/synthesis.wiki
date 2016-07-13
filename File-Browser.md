<a name="top"></a>
**FileBrowser.cs** is a Unity scipt that contains that code for being able to look through file directories to load both the play fields and the robots

* [FileBrowser]()
  2. [FileBrowser()](#FileBrowser)
  3. [SelectList<T>()](#SelectList)
  4. [FileBrowserWindow()](#FileBrowserWindow)
  5. [Render()](#Render)
  6. [GetWindowRect()](#GetWindowRect)

FileBrowser
---
The class FileBrowser is the class that is used to navigate your computer directory to load the playing field and robots

<a name="FileBrowser()"></a>
#####```public``` FileBrowser(string windowTitle, bool allowEsc = true)
Opens the Application Date directory if the examples directory is unavailable
  * Parameters
    * ```windowTitle``` "String": A string to identify the title of the window
    * ```allowEsc``` "Boolean": A boolean to allow the usage of the escape button
  * Step-By-Step
    * Defines example directory location
    * Tries the example directory
    * Otherwise goes to the Application Data Directory

<a name="SelectList<T>()"></a>
#####```public static object``` SelectList<T>(IEnumerable<T> items, System.Func<T, string> stringify, string highlight)
Draws the given list as button and returns whichever one was selected
  * Parameters
    * ```items``` "IEnumerable<T>": The items in the list
    * ```stringify``` "System.Func<T, string>": Optional function to convert object to string
    * ```highlight``` "String": Optional currently selected item's string representation
  * Step-By-Step
    * Defines selected object
    * Checks if buttons are being selected
    * If so, changes background color of button; otherwise leaves it the same
    * Returns the selected object

Used in [FileBrowserWindow()](#FileBrowserWindow)

<a name="FileBrowserWindow()"></a>
#####```public void``` FileBrowserWindow(int idx)
Renders the browser window
  * Parameters
    * ```idx``` "Integer": A number that defines the window index
  * Step-By-Step
    * Defines variables
    * Gets the directory info of the current location
    * If the exit button is pressed, deactivates the window
    * If the up one level button button is pressed, goes up one level in the directory
    * Handles the directories list
    * If a directory was selected, jump there
    * Manually sets the location box and select button
    * Defines the different and actions to take when single-clicked or double-clicked

Used in [Render()](#Render)

<a name="Render()"></a>
#####```public void``` Render()
Renders the window if its active
  * Step-By-Step
    * If active is true, renders the window

<a name="GetWindowRect()"></a>
#####```public Rect``` GetWindowRect()
Gets the rect
  * Step-By-Step
    * Returns the window rect
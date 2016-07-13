<a name="top"></a>
**TextWindow.cs** is an GUI window that contains buttons label for the user to click on for choosing something

* [TextWindow](#TextWindow)
  1. [TextWindow()](#TextWindow)
  2. [Render()](#Render)
  3. [GetWindowRect()](#GetWindowRect)

<a name="TextWindow"></a>
TextWindow
---
<a name="TextWindow"></a>
#####```public``` TextWindow(string title, Rect rect, string[] labelTitles, Rect[] labelRects, string[] buttonTitles, Rect[] buttonRects)
Creates a [TextWindow](#TextWindow) object
 * Parameters:
  * ```string``` title: Title of the window
  * ```Rect``` rect: [Rect](#Rect) object that contains the window position
  * ```string[]``` labelTitles: Content of each text box
  * ```string[]``` labelRects: [Rect](#Rect) object that contains the window position for each text box
  * ```string[]``` buttonTitles: Content of each button
  * ```string[]``` buttonRects: [Rect](#Rect) object that contains the window position for each button

 * Step by step:
  * Sets the objects title and labels to the passes in title and labels

<a name="Render"></a>
#####```public void``` Render()
Renders the [TextWindow](#TextWindow) object
 * Parameters: None

 * Step by step:
  * Renders the [TextWindow](#TextWindow) and its buttons

<a name="GetWindowRect"></a>
#####```public Rect``` GetWindowRect()
Returns the [Rect]() of this [TextWindow](#TextWindow)
 * Parameters: None

 * Step by step:
  * Returns the [Rect]() of this [TextWindow](#TextWindow)

Used in [Init]()

***
  
[Back to top ↑](#top)
<a name="top"></a>
**DialogWindow.cs** is an GUI window that contains buttons label for the user to click on for choosing something

* [DialogWindow](#DialogWindow)
  1. [DialogWindow()](#DialogWindow)
  2. [Render()](#Render)
  3. [GetWindowRect()](#GetWindowRect)

<a name="DialogWindow"></a>
DialogWindow
---
<a name="DialogWindow"></a>
#####```public``` DialogWindow(string title, params string[] labels)
Creates a [DialogWindow](#DialogWindow) object
 * Parameters:
  * ```string``` title: Title of the window
  * ```string[]``` labels: Titles for all the labels (buttons)

 * Step by step:
  * Sets the objects title and labels to the passes in title and labels

<a name="Render"></a>
#####```public void``` Render()
Renders the [DialogWindow](#DialogWindow) object
 * Parameters: None

 * Step by step:
  * Renders the [DialogWindow](#DialogWindow) and its buttons

<a name="GetWindowRect"></a>
#####```public Rect``` GetWindowRect()
Returns the [Rect]() of this [DialogWindow](#DialogWindow)
 * Parameters: None

 * Step by step:
  * Returns the [Rect]() of this [DialogWindow](#DialogWindow)

```c#
DialogWindow dialogWindow = new DialogWindow("Title of Window", "Button 1", "Button 2");
```
* Creates a DialogWindow object named "dialogWindow" with a tile of "Title of Window" with two buttons, named "Button 1" and "Button 2" respectively.

Used in [Init]()

***
  
[Back to top ↑](#top)
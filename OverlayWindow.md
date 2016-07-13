<a name="top"></a>
```OverlayWindow``` is an interface that [DialogWindow](DialogWindow) and [TextWindow](TextWindow) inherit from. It provides basic attributes and methods for GUI windows like an ```Active``` and ```OnComplete``` member variables and [Render()](#Render) and [GetWindowRect()](#GetWindowRect) methods.

* [OverlayWindow](#OverlayWindow)
  1. [Render()](#Render)
  2. [GetWindowRect()](#GetWindowRect)

<a name="OverlayWindow"></a>
OverlayWindow
---
<a name="Render"></a>
#####```public void``` Render()
Renders this GUI windows
 * Parameters: None

 * Step by step: Implemented in child class

<a name="GetWindowRect"></a>
#####```public void``` GetWindowRect()
Returns this GUI windows ```Rect```
 * Parameters: None

 * Step by step: Implemented in child class

```c#
OverlayWindow window = new DialogWindow("Title", "Button1", "Button2");
````

Used in [DialogWindow](DialogWindow), [TextWindow](TextWindow) and, [init](Init)

***

[Back to top ↑](#top)
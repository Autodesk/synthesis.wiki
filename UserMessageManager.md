<a name="top"></a>
Responsible for rendering timed messages at the bottom of the screen

* [UserMessage](#UserMessage)
* [UserMessageManager](#UserMessageManager)
  1. [Dispatch()](#Dispatch)
  2. [Render()](#Render)

<a name="UserMessage"></a>
UserMessage
---
Class to contain data about the message like, message, foreground, background, and lifetime

<a name="UserMessageManager"></a>
UserMessageManager
---
<a name="Dispatch"></a>
#####```public static void``` Dispatch(String msg, float ttl, Color foreground, Color background)
Adds the message to the render list
 * Parameters:
  * ```String``` msg: The msg to display
  * ```float``` ttl: The lifetime of the message in seconds, ttl = "time to live"
  * ```Color``` foreground: Foreground color
  * ```Color``` background: Background color

 * Step by step:
  * Locks the ```messages``` object to prevent other threads from modifying it at the same time
  * Adds a new [UserMessage](#UserMessage) object to the ```messages``` list

<a name=""></a>
#####```public static void``` Dispatch(String msg, float ttl)
Adds the message to the render list using default foreground and background colors
 * Parameters:
  * ```String``` msg: The msg to display
  * ```float``` ttl: The lifetime of the message in seconds, ttl = "time to live"

 * Step by step:
  * Calls [Dispatch(String msg, float ttl, Color foreground, Color background)](#Dispatch) using default foreground and background colors

<a name="Render"></a>
#####```public static void``` Render()
Renders all the messages in the ```messages``` list
 * Parameters: None

 * Step by step:
  * Locks the ```messages``` list to prevent other threads from modifying it at the same time
  * Renders all the messages in order starting with the newer on being displayed vertically above it
  * Clears the ```messages``` list if its life time is less than 0

```c#
UserMessageManager.Dispatch("Invalid selection!", 10f);
UserMessageManager.Dispatch("Hello World!", 10f, Color.white, new Color(0f, 0f, 0f, 0.9f));
```

Used in [Init]()

***
  
[Back to top ↑](#top)
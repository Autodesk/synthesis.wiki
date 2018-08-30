## Creating User Interfaces for the Simulator

### Introduction

Most video games have relatively simple user interfaces, and don't include windowing systems, advanced configuration menus, and other complicated interfaces seen in CAD software, for example. However, Synthesis, a simulator with a magnitude of features packed into a single user interface, needs to somehow implement complex interfaces in a modular, extensible way. This guide will explain how to effectively implement the back-end for user interfaces in Synthesis using the [simulator's state machine](https://github.com/Autodesk/synthesis/wiki/The-Simulator-State-Machine) and a couple other helper classes. To learn about user interface design for the simulator, see the Synthesis UI design tutorial and style guide (coming soon). This guide assumes that the UI we're implementing has already been designed in a Unity scene. 

**Note:** If you are not familiar with the simulator's state machine, please read [this guide](https://github.com/Autodesk/synthesis/wiki/The-Simulator-State-Machine) before continuing.

In the earlier stages of the Synthesis simulator, user interfaces were implemented in large, monolithic classes containing all button callbacks and UI control code. Switching between menus required manually disabling all currently active UI elements, then enabling the new UI elements. Adding a new panel or window meant adding the code to disable it in several different places. Even the main menu, a relatively simple user interface, had an 800 LOC class managing its control.

When the state machine was integrated into the simulator, we saw an opportunity to use the state machine to improve the ease of development for user interfaces. After the re-implementation was complete, UI extensibility was improved, and there was even a noticeable performance benefit since parts of the UI could wait to load until they were needed by the user.

### Setting Up the Canvas GameObject

To start, we need to set up the root UI `GameObject` with the `Canvas` component. Start by clicking on the root `GameObject`, then clicking "Add Component" in the Inspector. Search "State Machine", and select the result. Ultimately, it doesn't matter where the `StateMachine` component is added (as long as it's not a component of a linked `GameObject`), but it's most convenient to attach it to the root `GameObject`.

Now, create a new C# script for controlling the user interface, and name it likewise (e.g. "MenuUI.cs"). Attach this script to the root `GameObject`.

### Setting Up the UI Control Class

Now, let's start setting up the UI control script we just created. First, let's define the class as a singleton `MonoBehaviour` script and establish a reference to the `StateMachine` we added to the root `GameObject`.

```
/// <summary>
/// The main controller of the menu's user interface.
/// </summary>
public class MenuUI : MonoBehaviour
{
    /// <summary>
    /// The global <see cref="MenuUI"/> instance.
    /// </summary>
    public static MenuUI Instance { get; private set; }

    /// <summary>
    /// The <see cref="StateMachine"/> controlling the user interface.
    /// </summary>
    public StateMachine UIStateMachine { get; private set; }

    /// <summary>
    /// Sets the global <see cref="MenuUI"/> instance.
    /// </summary>
    private void Awake()
    {
        Instance = this;
    }

    /// <summary>
    /// Initializes the user interface.
    /// </summary>
    private void Start()
    {
        UIStateMachine = GetComponent<StateMachine>();
    }
}
```

A few things to take away from this snippet:
* Since there will only be one instance of this class, making it a singleton enables easy access from anywhere else in the code. To better understand the advantages of using a singleton, see [this explanation](https://github.com/Autodesk/synthesis/wiki/Writing-Conventional-Simulator-Code#dont-hunt-for-objects).
* We've made `UIStateMachine` a property with public get access. This, in combination with implementing the singleton design pattern, allows us to change the state of the UI easily from anywhere in the code (e.g. `MenuUI.Instance.UIStateMachine.ChangeState(...)`).
* We're using XML comments liberally, as it helps other developers understand how the code works. Be sure to update your comments as you add functionality to your methods. For the sake of keeping this guide succinct, code snippets will be shown without XML comments moving forward.

#### Linking UI `GameObject`s to `State`s

To allow the `UIStateMachine` to toggle UI controls automatically as the active `State` changes, we need to link UI `GameObject`s to their corresponding `State`s. To link part of the UI to a `State`, we usually link using the `GameObject` containing the top-level `Panel` component. Let's add a method to our script to link such a `GameObject` to the `UIStateMachine`:

```
private void LinkPanel<T>(string panelObjectName) where T : State
{
    GameObject panelObject = Auxiliary.FindGameObject(panelObjectName);

    if (panelObject != null)
        UIStateMachine.Link<T>(panelObject);
}
```

**Note:** `Auxiliary.FindGameObject()` has the ability to find `GameObject`s that are disabled, unlike `GameObject.Find()`. Since the user interface may start with many disabled components, `Auxiliary.FindGameObject()` is the right choice here.

Now, let's create a method to link each panel to their corresponding `State`:

```
private void LinkPanels()
{
    // Add statements like the one below for each GameObject containing a root Panel component.
    // LinkPanel<HomeScreenState>("HomeScreen");
}
```

Keep in mind that "HomeScreen" is the name of the `GameObject` containing the root `Panel` component, and `HomeScreenState` is a `State` that we would have to implement (we'll cover that in a later section).

Now let's call `LinkPanels()` from the `Start()` method of this class. The `Start()` method should now look something like this:

```
private void Start()
{
    UIStateMachine = GetComponent<StateMachine>();
    LinkPanels();
}
```

#### Enabling UI Callbacks

We will soon begin implementing `State` classes for each view in the UI. But first, we need a way to link button click events to methods in their respective states. Thankfully, we don't have to link each button manually, as we normally would in Unity. We can perform this action automatically by putting this line in the `Start()` method of our script:

`UICallbackManager.RegisterButtonCallbacks(UIStateMachine, gameObject);`

Now, every time a descendant button of `gameObject` is clicked, the `UICallackManager` will call a method in the active `State` running in `UIStateMachine` with the name `On[ButtonName]Clicked()`. If such a method can't be found (either because it's not implemented or due to a misspelling), a warning will be logged in the Unity Console saying so.

**Note:** `UICallbackManager` supports other types of selectables, including toggles and dropdowns. Selectables that can have more than one value (e.g. dropdown options or on/off toggle), the callback in the active state will be called `On[SelectableName]ValueChanged(...)` with the parameter being the new value held by the selectable. If `UICallbackManager` does not support a selectable you're using, it is simple to add such a method to `UICallbackManager`.

Our basic UI control script should now look something like this:

```
/// <summary>
/// The main controller of the menu's user interface.
/// </summary>
public class MenuUI : MonoBehaviour
{
    /// <summary>
    /// The global <see cref="MenuUI"/> instance.
    /// </summary>
    public static MenuUI Instance { get; private set; }

    /// <summary>
    /// The <see cref="StateMachine"/> controlling the user interface.
    /// </summary>
    public StateMachine UIStateMachine { get; private set; }

    /// <summary>
    /// Sets the global <see cref="MenuUI"/> instance.
    /// </summary>
    private void Awake()
    {
        Instance = this;
    }

    /// <summary>
    /// Initializes the user interface.
    /// </summary>
    private void Start()
    {
        UIStateMachine = GetComponent<StateMachine>();
        LinkPanels();
        UICallbackManager.RegisterButtonCallbacks(UIStateMachine, gameObject);
    }

    /// <summary>
    /// Links individual panels with their respective <see cref="State"/>s.
    /// </summary>
    private void LinkPanels()
    {
        // Add statements like the one below for each GameObject containing a root Panel component.
        // LinkPanel<HomeScreenState>("HomeScreen");
    }

    /// <summary>
    /// Links a panel to the provided <see cref="State"/> type from the panel's name.
    /// </summary>
    /// <typeparam name="T"></typeparam>
    /// <param name="panelName"></param>
    private void LinkPanel<T>(string panelObjectName) where T : State
    {
        GameObject panelObject = Auxiliary.FindGameObject(panelObjectName);

        if (panelObject != null)
            UIStateMachine.Link<T>(panelObject);
    }
}
```

Don't forget to update `LinkPanels()` when you add new `State`s!
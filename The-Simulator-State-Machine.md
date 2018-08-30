## The Simulator State Machine

### Introduction

The simulator’s state machine was created to make it easy to add features that are completely separated from the rest of the simulation environment. In other words, the state machine enables developers to create a feature that, when enabled, disables other features in the simulator until the user is done using said feature. Examples of existing features that utilize the state machine are resetting the robot position, specifying score zones, and viewing a replay. It wouldn’t make sense if, for example, you could pick up and release game pieces while resetting the robot’s spawn point, so the state machine automatically disables that feature and separates the reset spawn point mode from the rest of the simulator.

If you find yourself writing code that manually disables many other features to avoid them from clashing with the feature you intend to add, you may want to consider utilizing the state machine.

This guide will provide a deep overview of how the state machine works before diving into its specific use cases.

### Overview

The state machine contains a stack of `State`s. When a state is pushed onto the state machine’s stack, the new state becomes active, and the one below it becomes disabled. To return to the previous state, the state on the top of the stack is popped off. Each state can implement methods like those available in a `MonoBehaviour` script. `GameObject`s and `MonoBehaviour` scripts can be linked to a state so they are enabled and disabled with their corresponding state.

There can be multiple state machines in a Unity scene, but there is usually one “scene global” instance, which can be accessed via the static `StateMachine.SceneGlobal` property. The global state machine has precedence over any other state machine in the scene. Some examples of states that are run by the global state machine are the main simulator state, replay mode state, and robot reset position configuration state. There are usually secondary state machines for controlling the user interfaces within global states.

### State Lifecycle

Here is the general lifecycle of a state as it is pushed and popped from a state machine’s stack:

![](images/StateMachineFlow.PNG)

`State`s can implement many methods analogous to `MonoBehaviour` methods, like `Update()`, `LateUpdate()`, `FixedUpdate()`, and `OnGUI()`. `Awake()` and `Start()` are similar to the `Awake()` and `Start()` `MonoBehaviour` methods respectively, but with some notable differences. The `Awake()` method is called just _after_ the state gets pushed as the new "active" state in a `StateMachine`, but just _before_ objects linked to the state are enabled (we'll cover object linking in a later section). The `Start()` method is also called when the state gets pushed, but just _after_ objects linked to the state are enabled. Generally, the `Awake()` method is used to initialize simple class fields or properties (like a constructor does), while the `Start()` method handles any initialization regarding objects linked to the state.

**Note**: Unlike `MonoBehaviour` scripts, you _can_ implement constructors in `State`s. Just remember that the constructor will be called once when the state is created, but will not be called again when the state is pushed to a `StateMachine`. Also note that the `State`'s `StateMachine` property will be `null` in the constructor, since the `State` does not have a `StateMachine` running it yet. Save initialization that requires the `StateMachine` for the `Awake()` or `Start()` methods.

### Changing States

There are three methods used for changing a `StateMachine`'s active state:

* `void StateMachine.PushState(State state)`
* `State StateMachine.PopState()`
* `void StateMachine.ChangeState(State state, bool hardReset = true)`

`PushState()` simply pushes the given state onto the `StateMachine`'s stack, disabling the currently active state if it exists.

`PopState()` pops the active state off the `StateMachine`'s stack, re-enabling the new topmost state if it exists. If the `StateMachine` has no states in its stack when `PopState()` is called, then `null` is returned. Otherwise, the popped `State` is returned, indicating that the pop was successful.

`ChangeState()` is used to replace one or more states with the state provided. If the `hardReset` argument is left to its default value `true`, then all states on the `StateMachine`'s stack will be popped and the given state will be pushed. If `hardReset` is changed to `false`, then the given state will become a drop-in replacement for the active state, if it exists, without temporarily enabling any states lower on the stack.

### Object Linking

If you want a `GameObject` or `MonoBehaviour` script to become enabled and disabled with a specific `State`, it is possible to link the `GameObject` or `MonoBehaviour` to the desired state. This can be done via the `StateMachine.Link<T>()` method.

Let's analyze the two overloads for the `Link<T>()` method:

* `void StateMachine.Link<T>(Behaviour behaviour, bool enabledByDefault = true, bool useStrictLinking = true) where T : State`
* `void StateMachine.Link<T>(GameObject gameObject, bool enabledByDefault = true, bool useStrictLinking = true) where T : State`

The only difference between these two method signatures is the first parameter; the first overload takes a `Behaviour`, and second takes a `GameObject`. The first overload would be used when linking a specific _component_ of a `GameObject` to the given type of `State`. This is useful if you want a `GameObject` to stay enabled between multiple states, but want parts of its functionality change from state to state. The second overload would be used if you want a `GameObject` to stay enabled only during the lifetime of the state to which it is linked. Keep in mind that when a `GameObject` is disabled, all of its children are disabled as well, so you don't have to worry about manually linking all the children of an already-linked parent `GameObject`.

The second parameter for the `Link<T>()` method, `enabledByDefault`, indicates if the linked object should be initially enabled when its linked state becomes active. If this parameter is specified as `false`, then the linked object will not get automatically enabled when its state becomes active.

**Important**: The `enabledByDefault` parameter only specifies the initial "enabled" status of the linked object. The `StateMachine` preserves each object's "enabled" status as their state gets paused and reactivated. For example, if an object was linked to a state with 'enabledByDefault' set to `false`, but was enabled before a different state became active, then the linked object will become re-enabled when its state becomes active again to restore its last "enabled" status.

The third and final parameter, `useStrictLinking`, is rarely changed from its default value, but is included to provide functionality for specific edge situations. When this value is changed to `false`, the linked object will retain its 
"enabled" status if another state is pushed on top of its linked state, but will become disabled after its linked state gets popped from its `StateMachine`. The usefulness of this parameter is best described by a theoretical situation:

Suppose `GameObject A` is a parent of `GameObject B`. `A` is linked to a `State state1`, while `B` is linked to a `State state2`. Suppose both `state1` and `state2` use the same `StateMachine`. If `state2` is pushed on top of `state1`, then `A` will become disabled and `B` will become enabled. However, since `B` is a child of `A`, `B` will inherit the "enabled" state of `A`, and will therefore stay disabled, even though `B` was supposed to be enabled with `state2`. Sometimes this behavior is desired, but that often isn't the case (especially in user interfaces). By linking `A` with `useStrictLinking` set to `false`, `A` will stay enabled even if another state (like `state2`) is pushed on top of `state1`. Thus, `B` will become enabled and disabled with `state2`, as intended.

#### Linking a `MonoBehaviour` Script to a `State`

There are a couple valid ways to link a custom `MonoBehaviour` script to a `State`. First, we'll cover the manual-linking style, and then we'll try the simpler, `LinkedMonoBehaviour` style.

Here's how to manually link a `MonoBehaviour` script to a theoretical `MyCustomState` state:

```
public class CustomBehaviour : MonoBehaviour
{
    private MyCustomState state;

    private void Awake()
    {
        StateMachine.SceneGlobal.Link<MyCustomState>(this);
    }

    private void OnEnable()
    {
        state = StateMachine.SceneGlobal.CurrentState as MyCustomState;
    }

    // ...
}
```

This layout will link your script and give your `MonoBehaviour` script a `state` field representing the active state that the script is linked to.

However, since the above technique requires a considerable amount of setup, the `LinkedMonoBehaviour` class was created to simplify things. By extending `LinkedMonoBehaviour<MyCustomState>` instead of the standard `MonoBehaviour`, we can reduce the above code snippet to the following:

```
public class CustomBehaviour : LinkedMonoBehaviour<MyCustomState>
{
    // ...
}
```

Much better!

Keep in mind that the `LinkedMonoBehaviour` class is not a 100% solution. If your class derives from a different type of `Behaviour` (e.g. `NetworkBehaviour`), then `LinkedMonoBehaviour` will not work. However, `LinkedMonoBehaviour` is the way to go in the vast majority of cases.

**Note**: If you intend to implement the `Awake()` or `OnEnable()` methods in a `LinkedMonoBehaviour` script, you must mark them as `override` and call `base.Awake()` or `base.OnEnable()` respectively as the first statement in the method. For more information, see [this warning about inheritance in Unity](https://github.com/Autodesk/synthesis/wiki/Writing-Conventional-Simulator-Code#be-careful-with-inheritance).
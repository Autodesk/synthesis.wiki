## The Simulator State Machine

### Introduction

The simulator’s state machine was created to make it easy to add features that are completely separated from the rest of the simulation environment. In other words, the state machine enables developers to create a feature that, when enabled, disables other features in the simulator until the user is done using said feature. Examples of existing features that utilize the state machine are resetting the robot position, specifying score zones, and viewing a replay. It wouldn’t make sense if, for example, you could pick up and release game pieces while resetting the robot’s spawn point, so the state machine automatically disables that feature and separates the reset spawn point mode from the rest of the simulator.

If you find yourself writing code that manually disables many other features to avoid them from clashing with the feature you intend to add, you may want to consider utilizing the state machine.

This guide will provide a deep overview of how the state machine works before diving into its specific use cases.

### Overview

The state machine contains a stack of `State`s. When a state is pushed onto the state machine’s stack, the new state becomes active, and the one below it becomes disabled. To return to the previous state, the state on the top of the stack is popped off. Each state can implement methods like those available in a `MonoBehaviour` script. `GameObject`s and `MonoBehaviour` scripts can be linked to a state so they are enabled and disabled with their corresponding state.

There can be multiple state machines in a Unity scene, but there is usually one “scene global” instance. The global state machine has precedence over any other state machine in the scene. Some examples of states that are run by the global state machine are the main simulator state, replay mode state, and robot reset position configuration state. There are usually secondary state machines for controlling the user interfaces within global states.

### State Lifecycle

Here is the general lifecycle of a state as it is pushed and popped from a state machine’s stack:

![](images/StateMachineFlow.PNG)

`State`s can implement many methods analogous to `MonoBehaviour` methods, like `Update()`, `LateUpdate()`, `FixedUpdate()`, and `OnGUI()`. `Awake()` and `Start()` are similar to the `Awake()` and `Start()` `MonoBehaviour` methods respectively, but with some notable differences. The `Awake()` method is called just _after_ the state becomes the new "active" state in a `StateMachine`, but just _before_ objects linked to the state are enabled (we'll cover object linking in the next section). The `Start()` method is called just _after_ objects linked to the state are enabled. Generally, the `Awake()` method is used to initialize simple class fields or properties (like a constructor), while the `Start()` method handles any initialization regarding objects linked to the state.

Note: Unlike `MonoBehaviour` scripts, you _can_ implement constructors in `State`s. Just remember that the constructor will be called once when the state is created, but will not be called again when the state is pushed to a `StateMachine`. Also note that the `State`'s `StateMachine` property will be `null` in the constructor, since the `State` does not have a `StateMachine` running it yet. Save initialization that requires the `StateMachine` for the `Awake()` or `Start()` methods.

### Object Linking

If you want a `GameObject` or `MonoBehaviour` script to become enabled and disabled with a specific `State`, it is possible to link the `GameObject` or `MonoBehaviour` to the desired state. This is possible via the `StateMachine.Link<T>()` method.

[This page is a work in progress]

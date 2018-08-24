##  Adding a Big Feature to the Simulator

### Introduction

Historically, making large additions or changes to the simulator has been a challenge. Unity’s flexible component model gives the developer a plethora of options to choose from regarding where and how to add a new feature. Unfortunately, as different developers added their own features using distinct techniques, code organization and reusability were greatly reduced. When adding a new feature, developers would often create their own version of already existing code to specifically suit their needs. Recently, the Synthesis team has put an emphasis on code modularity, consistency, and reusability. While the simulator code is far from perfect, large steps have been taken to increase code quality.

This guide will describe how to write modular, consistent, and reusable code in the Synthesis simulator using the Synthesis team’s currently implemented strategies. We will start by covering what first steps should be taken when adding a feature, and then we’ll dive in to how to use different techniques for varying types of features.

To reiterate a point made in the preface, please keep in mind that some ideas expressed in this guide are subject to change. If you have a concept to help improve existing techniques or implement a new system altogether, discuss it with the Synthesis team, integrate the changes, and update this document.

### First Steps when Adding a Feature

If you’re adding a feature that heavily utilizes existing code, the first thing you should do (especially if you are new to the codebase) is to familiarize yourself with the code that relates to the feature you intend to add. The better you understand how the existing code works, the easier it will be to add your own additions to it, and the more comfortable you’ll be restructuring existing code to accommodate for such additions. If you’re having a difficult time finding a way to extend the existing code, don’t be scared to modify it! There’s a good chance the author of the existing code didn’t anticipate that anyone would be making additions to it, so making the existing code more extensible will make your life easier, as well as the lives of everyone else who touches that code after you. This is a much better approach than “putting a band-aid” on top of the existing code without changing any of it. However, if the existing code is still being actively changed by the author, it would be a good idea to discuss your proposed changes with the author, so you don’t foil their existing plans.

Contrarily, if you are adding a feature that does not rely heavily on existing code, it would be wise to find patterns in how similar features have been implemented in the past and keep those patterns in mind when creating your new feature. Some of those patterns have been discussed in the [previous guide](https://github.com/Autodesk/synthesis/wiki/Writing-Conventional-Simulator-Code), and a couple patterns will be discussed in the following sections.

### The Simulator State Machine

The simulator’s state machine was created to make it easy to add features that are completely separated from the rest of the simulation environment. In other words, the state machine enables developers to create a feature that, when enabled, disables other features in the simulator until the user is done using said feature. Examples of existing features that use the state machine are resetting the robot position, specifying score zones, and viewing a replay. It wouldn’t make sense if, for example, you could pick up and release game pieces while resetting the robot’s spawn point, so the state machine automatically disables that feature and separates the reset spawn point mode from the rest of the simulator.

If you find yourself writing code that manually disables many other features to avoid them from clashing with the feature you intend to add, you may want to consider utilizing the state machine.

The state machine is perhaps the most important topic in this page to understand. To learn about the state machine in full depth, click [here](https://github.com/Autodesk/synthesis/wiki/The-Simulator-State-Machine).

### Tips for Testing

As you’re developing your feature, take occasional breaks to test your code thoroughly. By catching bugs early on, it becomes easy to make structural changes, while waiting to test until the feature is implemented makes restructuring much more difficult. Furthermore, be sure to test other aspects of the simulator to make sure your feature did not break anything else.

### Building User Interfaces

User interface implementation is a large topic to cover, so it will be explained in full detail in the [next section](https://github.com/Autodesk/synthesis/wiki/Creating-User-Interfaces-for-the-Simulator).

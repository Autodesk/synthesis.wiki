## Creating User Interfaces for the Simulator

### Introduction

Most video games have relatively simple user interfaces, and don't include windowing systems, advanced configuration menus, and other complicated interfaces seen in CAD software, for example. However, Synthesis, a simulator with a magnitude of features packed into a single user interface, needs to somehow implement complex interfaces in a modular, extensible way. This guide will explain how to effectively implement the back-end for user interfaces in Synthesis using the [simulator's state machine](https://github.com/Autodesk/synthesis/wiki/The-Simulator-State-Machine) and a couple other helper classes. To learn about user interface design for the simulator, see the Synthesis style guide (coming soon).

**Note:** If you are not familiar with the simulator's state machine, please read [this guide](https://github.com/Autodesk/synthesis/wiki/The-Simulator-State-Machine) before continuing.

In the earlier stages of the Synthesis simulator, user interfaces were implemented in large, monolithic classes containing all button callbacks and UI control code. Switching between menus required manually disabling all currently active UI elements, then enabling the new UI elements. Adding a new panel or window meant adding the code to disable it in several different places. Even the main menu, a relatively simple user interface, had an 800 LOC class managing its control.

When the state machine was integrated into the simulator, we saw an opportunity use the state machine to improve the ease of development for user interfaces. After the re-implementation was complete, UI extensibility was improved, and there was even a noticeable performance benefit since parts of the UI could wait to load until they were needed by the user.

[This page is a work in progress]
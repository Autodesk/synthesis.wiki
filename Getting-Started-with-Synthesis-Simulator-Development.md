# Getting Started with Synthesis Simulator Development
## Preface
### About this guide
This document will provide guidance in getting started with Synthesis simulator development. First, we will cover simple concepts, like naming conventions and documentation style, and then we’ll dive into the deeper topics, like the process of adding new features to the simulator. As a Synthesis developer, please keep in mind that this document should not serve as a sacred doctrine for writing simulator code. Instead, it should be modified and appended when changes are made in the design/direction of the simulator. If you have an idea that could help make the simulator codebase more robust, share it with the simulator team so its feasibility and effectiveness can be evaluated (or contact bxd@autodesk.com if you are not an Autodesk intern).

At the time of this document’s initial writing, not all the code in the simulator conforms to the way this document suggests things should be done (largely the purpose for this document’s writing, in fact). So, please do not be alarmed if you come across a section of code that completely contradicts something mentioned in this guide. Creating a more consistent codebase is still a work in progress.

This guide consists of the following pages:
* [Running and Debugging the Simulator](https://github.com/Autodesk/synthesis/wiki/Running-and-Debugging-the-Simulator)
* [Using GitHub to Submit Your Changes](https://github.com/Autodesk/synthesis/wiki/Using-GitHub-to-Submit-Your-Changes)
* [Writing Conventional Simulator Code](https://github.com/Autodesk/synthesis/wiki/Writing-Conventional-Simulator-Code)
* [Adding a Big Feature to the Simulator](https://github.com/Autodesk/synthesis/wiki/Adding-a-Big-Feature-to-the-Simulator)
* [Creating User Interfaces for the Simulator](https://github.com/Autodesk/synthesis/wiki/Creating-User-Interfaces-for-the-Simulator)

### Intended Audience
This guide is intended for both Synthesis interns and those who simply have an interest in contributing to the development of the simulator. This document assumes that the reader already has some experience in programming but is not necessarily an expert with C# or Unity development. However, the intention of this guide is not to teach the reader how to write C# or Unity code, but to provide a set of smaller specifications to help the developer write code the way it’s supposed to be done specifically for the simulator.

For a quick-start with C# programming, click [here](https://docs.microsoft.com/en-us/dotnet/csharp/quick-starts/). To get started with Unity development, click [here](https://unity3d.com/learn/tutorials).

Let's start with the first section: [Running and Debugging the Simulator](https://github.com/Autodesk/synthesis/wiki/Running-and-Debugging-the-Simulator).
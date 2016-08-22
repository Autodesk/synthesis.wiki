* [Home](https://github.com/Autodesk/synthesis/wiki/Bullet-OpenTK-Simulation-Documentation-2016)
  * Project Details and Build Instructions

There are a few projects in the engine research folder, all of the bullet sharp development happens in the “Simulation_RD” project, while all of the openTK is in the “OpenTKbuild” project. I will only be covering the simulation project, as that is what I worked on.

When you download the project, you will need to do two things: get the DLLs necessary and the nugget packages. The nugget packages are the easy part; if you haven’t used these before, try to build the project and a quick loading screen displaying “getting nugget packages” or something of that sort. As for the DLLs, they might be in the Lib folder of the root of the project. If they are not, then most likely somebody moved them because they didn’t like the fact that there were compiled binaries in github. If this is the case, then Charlie is the person to talk to.

The project needs to be run in x64, as that is what the bullet library is compiled for. Both debug and release modes should work.

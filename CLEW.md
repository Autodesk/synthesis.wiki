##CLEW

###How we use it:
CLEW is an OpenCL extension wrangler used in the robot and field exporters to increase export speed.

###Why we don't make CLEW a submodule:
There might be some question concerning why we use a copy of the CLEW library in this repository instead of creating it as a sub-module. Each item in this repository is compiled either statically or dynamically into a library that can be referenced by various components of our application. Including raw CLEW source files would be inconsistent with the way everything else works, which is one reason why we use a Visual Studio project to compile CLEW into .lib files for static linking. Another goal is to make sure that someone can clone the repository and expect it to compile without modifying any paths, and putting CLEW into a Visual Studio project format makes this a cleaner process.
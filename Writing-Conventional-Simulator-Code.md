## Writing Conventional Simulator Code

It is common for new Synthesis developers to jump right in to making changes without following conventions used by the rest of the codebase. This section will provide guidance for writing code so that others can’t tell who wrote it purely based on the way it looks.

### Naming Conventions

It is a common mistake for non-C# programmers to use Java or C++ conventions in the code they write for the simulator. If you are not completely familiar with C# naming conventions, please click [here](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines).

Additional note: Please be sure to use professional variable names. Don’t make any intentional puns or jokes, and don’t use silly variable names like `joe` or `swagMoney`.

### Namespaces

Each class should belong to a namespace. The namespace name is determined by the folder structure containing the active file, prefixed with `Synthesis`. For example, if a file was contained in the local directory `GUI\Scrollables`, then its class would be part of the namespace `Synthesis.GUI.Scrollables`.

### Documentation

It is crucial to have thorough documentation so other developers know what your code does without having to take valuable time out of their day to decipher it. Thankfully, Visual Studio makes code documentation easy, especially for method documentation.

When you’ve finished writing a method, you can document it by typing `///` on the line directly above the method declaration. Visual Studio will automatically generate an XML outline with summary, parameter, and return value tags. Your job is simply to fill in the blanks.

The advantage of using XML comments as described above is that Visual Studio’s Intellisense integrates with these types of comments directly. When you or another developer starts typing the method name, Visual Studio will automatically display documentation for that method, without there being a need to jump to the declaration of the method.

These XML comments can also be used with classes, properties, fields, etc.; they’re not just for documenting methods.

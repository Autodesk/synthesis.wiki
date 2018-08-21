## Writing Conventional Simulator Code

It is common for new Synthesis developers to jump right in to making changes without following conventions used by the rest of the codebase. This section will provide guidance for writing code that conforms to the styles of existing code.

### Naming Conventions

It is a common mistake for non-C# programmers to use Java or C++ conventions in the code they write for the simulator. If you are not completely familiar with C# naming conventions, please click [here](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines).

**Additional note**: Please be sure to use professional variable names. Don’t make any intentional puns or jokes, and don’t use silly variable names like `joe` or `swagMoney`.

### Namespaces

Each class should belong to a namespace. The namespace name is determined by the folder structure containing the active file, prefixed with `Synthesis`. For example, if a file was contained in the local directory `GUI\Scrollables`, then its class would be part of the namespace `Synthesis.GUI.Scrollables`.

### Documentation

It is crucial to have thorough documentation so other developers know what your code does without having to take valuable time out of their day to decipher it. Thankfully, Visual Studio makes code documentation easy, especially for method documentation.

When you’ve finished writing a method, you can document it by typing `///` on the line directly above the method declaration. Visual Studio will automatically generate an XML outline with summary, parameter, and return value tags. Your job is simply to fill in the blanks.

The advantage of using XML comments as described above is that Visual Studio’s Intellisense integrates with these types of comments directly. When you or another developer starts typing the method name, Visual Studio will automatically display documentation for that method, without there being a need to jump to the declaration of the method.

These XML comments can also be used with classes, properties, fields, etc.; they’re not just for documenting methods.

### General Tips for Writing Clean, Robust Code

#### Use Abstraction Liberally

It is a common mistake for developers to implement a feature similar to one that already exists by copying and pasting the code they need and modifying it to suit their specific purpose. This inevitably leads to a messy codebase and makes things challenging when changes are made to the code that was initially copied. When possible, separate the shared functionality into its own method or class, so the functionality can be reused in other places where needed. This topic will be expanded on in the next guide.

#### Avoid Monolithic Code

On a similar note to the last point, it is important to keep code as readable as possible. Ideally, each method should serve a single function, and each class should have a single purpose. Things like nested loops and methods with a large number of parameters generally correlate with code that is hard to read and maintain. [Cyclomatic complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity) is usually a decent indicator of how "complex" your code is. If a method receives a high cyclomatic complexity rating, that's a good sign it should be split up into multiple methods. To learn how to analyze code complexity metrics in Visual Studio, click [here](https://docs.microsoft.com/en-us/visualstudio/code-quality/how-to-generate-code-metrics-data).

#### Don't Hunt for Objects

We've all been there. We want to call a method `PerformOperation()` from a `CustomBehaviour` object that can only be accessed through a property of a `CustomScript` component of a `GameObject` with name "MyGameObject". So, we write

`GameObject.Find("MyGameObject").GetComponent<CustomScript>().CusomBehaviourInstance.PerformOperation();`

...right?

When possible, find a way to prevent statements like these. Not only are they difficult to read (and write!), but if any restructuring is done involving the objects referenced by the statement above, the code will likely break. One common solution to this issue is to use the [singleton design pattern](https://en.wikipedia.org/wiki/Singleton_pattern), but only for classes that are intended to have just one instance. `MonoBehaviour` singletons are implemented differently than other singletons, however. Here a simple example:

```
public class CustomBehaviour : MonoBehaviour
{
    public static CustomBehaviour Instance { get; private set; }

    private void Awake()
    {
        Instance = this;
    }

    // Other code not shown
}
```

This change would help us reduce the earlier line of code to

`CustomBehaviour.Instance.PerformOperation();`

Again, keep in mind that the singleton design pattern only works for classes that only have one instance. If `CustomBehaviour` had more than one instance, a different method of approach would need to pursued.

### Some Warnings for Unity Developers

#### Don't Implement a Constructor in a MonoBehaviour Script

In your Unity `MonoBehaviour` scripts, _never_ implement a constructor. Constructors are not supported in `MonoBehaviour` scripts and can produce strange results. Instead, implement the `Awake()` method.

#### Be Careful With Inheritance

When deriving from a base class that extends `MonoBehaviour`, be wary that the Unity `MonoBehaviour` methods (like `Start()`, `Update()`, etc.) will be _overridden_ if those methods are implemented in the derived class. To make the base class's `MonoBehaviour` methods behave like `virtual` methods, mark the methods as `virtual` in the base class, and `override` them in the derived class. Don't forget to call `base.[MethodName]()` in the override method in the derived class.

#### Don't Throw Everything in Update Methods

To maximize performance in Unity, it is important to avoid running code every frame that only needs to be executed once. For example, it doesn't make sense to reload a texture every `OnGUI()` call. Instead, it would be wise to load the texture in the `Start()` method once and render that loaded texture in `OnGUI()`.

It is especially important to avoid large heap allocations in update methods. When allocating heap memory that becomes unused at the end of each frame, the garbage collector (GC) has to constantly pause the simulator for a short period of time to free the unused memory. If you see frequent lag spikes while using the simulator, the GC is likely the culprit. Any time you create a new array, load a resource, or use the `new` operator to create an instance of a `class`, you are allocating heap memory. It is usually a good idea to move these types of allocations to `Awake()` or `Start()` methods when possible.

**Note**: Using the `new` operator to create `struct` instances allocates stack memory, which is not managed by the garbage collector. So it is acceptable, for example, to create a `new Vector3()` each frame, since `Vector3` is a `struct`.

Unity's profiling tool is very useful for finding out where heap memory is being allocated. To learn how to use Unity's profiling tool, click [here](https://docs.unity3d.com/Manual/ProfilerWindow.html).

***

To learn how to add big features to the simulator, continue to the [next guide](https://github.com/Autodesk/synthesis/wiki/Adding-a-Big-Feature-to-the-Simulator).
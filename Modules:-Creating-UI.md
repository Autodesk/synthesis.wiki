### What does Synthesis utilize to create UI?
In order to create UI, it is important to understand what tools Synthesis uses under the hood. The Synthesis simulator uses Unity, however, UI is not created using the traditional Unity UI, rather [UI Toolkit](https://docs.unity3d.com/2020.1/Documentation/Manual/UIElements.html) (formerly known as UI Elements) instead. UI Toolkit was chosen for its simplicity and ease of use.

This new form of UI uses two file types, both of which are commonly used, however named differently as they pertain specifically to Unity. The actual designing and structure of any UI is created using UXML (Unity's slightly modified XML format), while the appearance of content is managed using USS (Unity's slightly modified CSS format).

### Designing UI
While designing UI using XML and CSS manually may sound daunting, Unity has conveniently created [UI Builder](https://docs.unity3d.com/Packages/com.unity.ui.builder@0.8/manual/index.html) to entirely automate the generation of UXML and USS files in a drag-and-drop designer, somewhat similar to the [Windows Forms Designer](https://docs.microsoft.com/en-us/visualstudio/designers/walkthrough-windows-forms-designer?view=vs-2019). Utilizing UI Builder requires relatively no programming experience, and is now included in Unity by default so no installation of any external packages or resources is necessary. It can be accessed by going to `Window` -> `UI` -> `UI Builder`. Although this guide will not go into great detail about learning how to use the UI Builder, [this video](https://www.youtube.com/watch?v=t4tfgI1XvGs) by Unity should be more than enough to learn how to design some simple UI for your module.

It is recommended to use StyleSheets as often as possible while designing UI rather than modifying an individual object's styling properties. By doing so, creating similar UI in the future is much less time consuming. For those who have web experience, StyleSheets are always easier to maintain than inline styles, and the same applies for this use case.

Lastly, here is a list of currently supported data types in UI Builder that Synthesis supports:
- Visual Element
- Text
- Button
- TextField
- ListView

(support for more data types to come in later versions of Synthesis)

### Necessary UXML changes
Due to the nature of how modules operate in Synthesis, there are some minor changes required to successfully add your custom UI to a module.

**Change location of StyleSheet reference** If your UXML uses a StyleSheet, ensure that the reference is moved a level higher for the StyleSheet parser to correctly apply properties to _all_ UXML elements. Otherwise, the parser will not apply any style properties to any elements before its reference. For instance, move the Style reference from:

```
<ui:UXML xmlns:ui="UnityEngine.UIElements" xmlns:uie="UnityEditor.UIElements">
    <ui:VisualElement name="window" class="window" style="width: 500px; height: 400px;">
        <Style src="/Assets/UI/Window/USS/Window.uss" />
        <ui:VisualElement name="header" class="window-header-container">
```

to:

```
<ui:UXML xmlns:ui="UnityEngine.UIElements" xmlns:uie="UnityEditor.UIElements">
    <Style src="/modules/SynthesisCore/UI/uss/Window.uss" />
    <ui:VisualElement name="window" class="window" style="width: 500px; height: 400px;">
        <ui:VisualElement name="header" class="window-header-container">
```

**Update file paths to use relative module paths** When using the UI Builder, the paths generated to reference external files will be relative to a Unity project, not a Synthesis module. For instance, `style="background-image: url(&apos;/Assets/UI/images/test-image.png&apos;);` should have its path changed to something along the lines of `style="background-image: url(&apos;/modules/your_module/UI/images/test-image.png&apos;);`.

### Adding UI into a module
Implementing UI after creating it is very simple. Ideally in accordance with Synthesis' module file structure convention (link ex), add your generated UXML, USS, and any potential images to your module folder. Ensure that you have appropriately registered those files in the module metadata (link ex), otherwise they will not be recognized.

### Connecting UI to the simulator
Using the AssetManager and UIManager, connecting new UI is very straightforward. First, create an Asset instance of the desired UXML. StyleSheet references will automatically be parsed within the UXML.

`var testAsset = AssetManager.GetAsset<VisualElementAsset>("/modules/your_module/UI/uxml/TestAsset.uxml");`

Then, create a `Panel` instance using the desired information. The first constructor parameter is the name of the panel, then the Asset reference, and lastly an Action with a reference to the created VisualElement.
```
Panel testPanel = new Panel("Test Panel", testAsset,
    element => RegisterTestElements(element));
```

Finally, add the created `Panel` using the UIManager:
```
UIManager.AddPanel(testPanel);
```

Some other useful methods relating to a `Panel`:
```
UIManager.TogglePanel(testPanel);
UIManager.ShowPanel(testPanel);
UIManager.ClosePanel(testPanel);
```

### Assigning behaviors to elements within UI
After a `Panel` is added to the UI and shown on the screen, the interactive elements (such as buttons) still require assignment of behaviors. To do so is also quick and simple.

As previously shown above in `Panel` creation, an Action can be run when the `Panel` is created. Here is an example from the `Panel` example above:
```
private void RegisterTestElements(VisualElement visualElement)
{
    Button testButton = (Button) visualElement.Get("test-button"); // Get method takes a parameter of an element's name, which is set in the UI Builder
    testButton?.Subscribe(x =>
    {
       Logger.Log("Test button was pressed", LogLevel.Debug); 
    });
}
```
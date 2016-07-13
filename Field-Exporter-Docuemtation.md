# Field Exporter Documentation

## Program Flow Overview

[[Field_Exporter_Flow_Chart.png]]

## Code Docuemtation

### Program

The entry class of the Field Exporter that manages the Inventor Application, MainWindow, and ProcessWindow.

* Base class:
    * System.Object
* Members:
    * public static Inventor.Application INVENTOR_APPLICATION
        * The global Inventor application instance.
    * public static MainWindow MAINWINDOW
        * The global MainWindow instance.
    * public static ProcessWindow PROCESSWINDOW
        * The global ProgressWindow instance.
* Methods:
    * public static bool ConnectToInventor()
        * Attempts to connect to Autodesk Inventor and returns true if successful.
    * private static void ApplicationEvents_OnQuit(Inventor.EventTimingEnum BeforeOrAfter, Inventor.NameValueMap Context, out Inventor.HandlingCodeEnum HandlingCode)
        * Shows a message box allowing the user to reconnect to Inventor after it has been closed.
    * [STAThread] static void Main()
        * The main entry point for the application.

### MainWindow

* Base class:
    * System.Windows.Forms.Form
* Constructors:
    * public MainWindow()
        * Initializes a new instance of the MainWindow class.
* Methods:
    * public PhysicsGroupsTabControl GetPhysicsGroupsTabControl()
        * Returns the physicsGroupsTabControl instance.
    * private void MainWindow_Load(object sender, EventArgs e)
        * Prepares the window.
    * private void exitToolStripMenuItem_Click(object sender, EventArgs e)
        * Closes the window when the exitToolStripMenuItem is clicked.
    * private void resetSizeToolStripMenuItem_Click(object sender, EventArgs e)
        * Resets the size of the window.
    * private void alwaysOnTopToolStripMenuItem_Click(object sender, EventArgs e)
        * Toggles the TopMost property for the window.
    * private void tabControl_Selecting(object sender, TabControlCancelEventArgs e)
        * Prevents the user from switching tabs when the progress window is open.

### ProcessWindow

* Base class:
    * System.Windows.Forms.Form
* Constructors:
    * public ProcessWindow(IWin32Window owner, string title, string labelText, int minProgress, int maxProgress, Action Work, Action Complete)
        * Constructs a new ProgessWindow with the given owner, title, label, ProgressBar information, and actions.
* Members:
    * public enum ProcessState
        * Used for storing the state of a process.
    * public ProcessState currentState
        * Stores the current state of the process.
    * private Action Work
        * The Action called during the main process.
    * private Action Complete
        * The Action called when the main process terminates.
* Methods:
    * public void StartProcess()
        * Starts the main process.
    * public void SetProgress(int progress, string label)
        * Sets the progress of the ProgressBar.
    * private void cancelButton_Click(object sender, EventArgs e)
        * Terminates the main process and closes the window when the "Cancel" button is clicked.
    * private void backgroundProcess_DoWork(object sender, DoWorkEventArgs e)
        * Executes the work action.
    * private void backgroundProcess_ProgressChanged(object sender, ProgressChangedEventArgs e)
        * Updates the progress bar and label.
    * private void backgroundProcess_RunWorkerCompleted(object sender, RunWorkerCompletedEventArgs e)
        * Executes the complete action and disposes the form.

### ConfirmMoveDialog

Used when the user attempts to add components to a PhysicsGroup that are already added to another PhysicsGroup.

* Base class:
    * System.Windows.Forms.Form
* Constructors:
    * public ConfirmMoveDialog(string message)
        * Initializes a new instance of the ConfirmMoveDialog class with the supplied message.
* Methods:
    * public bool IsChecked()
        * Returns true if the check box is checked.

### EnterNameDialog

Used when the user is adding a new PhysicsGroup and is choosing a name, or is renaming a PhysicsGroup.

* Base class:
    * System.Windows.Forms.Form
* Constructors:
    * public EnterNameDialog()
        * Initializes a new instance of the EnterNameDialog class.
* Methods:
    * private void nameTextBox_TextChanged(object sender, EventArgs e)
        * Enables the OK button if the user has entered text, otherwise disables it.

### PhysicsGroupsTabControl

Defines the TabControl used for managing PhysicsGroups.

* Base class:
    * System.Windows.Forms.TabControl
* Constructors:
    * public PhysicsGroupsTabControl()
        * Initializes a new PhysicsGroupsTabControl instance.
* Members:
    * private CreatePhysicsGroupTabPage createTabPage
        * The TabPage used for creating new instances of ComponentPropertiesTabPage.
* Methods:
    * public AddComponentPropertiesTab()
        * Adds a ComponentPropertiesTab if the EnterNameDialog returns OK and the name isn’t already taken.
    * public List<PhysicsGroup> TranslateToPhysicsGroups()
        * Translates the information in each ComponentPropertiesTabPage to a list of PhysicsGroups.
    * public bool NodeExists(string key, params ComponentPropertiesTabPage[] excludedPages)
        * Scans each nonexcluded InventorTreeView and determines if they contain the supplied key.
    * public ComponentPropertiesTabPage GetParentTabPage(string key)
        * Returns the TabPage in which the given node is located.
    * public void RemoveNode(string key, params ComponentPropertiesTabPage[] excludedPages)
        * Scans each nonexcluded InventorTreeView and removes nodes with the supplied key.
    * private void PhysicsGroupsTabControl_Deselecting(object sender, TabControlCancelEventArgs e)
        * Checks if interaction events are enabled before switching tabs.
    * private void PhysicsGroupsTabControl_Selecting(object sender, TabControlCancelEventArgs e)
        * Adds a new tab if tabs already exist.
    * private void PhysicsGroupsTabControl_MouseClick(object sender, MouseEventArgs e)
        * Allows the user to right-click the tabs.

### ComponentPropertiesTabPage

Defines the TabPage used for containing and managing a PhysicsGroup.

* Base class:
    * System.Windows.Forms.TabPage
* Constructors:
    * public ComponentPropertiesTabPage(PhysicsGroupsTabControl physicsGroupsTabControl, string name)
        * Initalizes a new ComponentPropertiesTabPage with a specified parent and name.
* Members:
    * public PhysicsGroupsTabControl parentControl
        * The parent PhysicsGroupsTabControl.
    * public ComponentPropertiesForm childForm
        * The child ComponentPropertiesForm.
    * private ContextMenu rightClickMenu
        * Right-click menu options.
* Methods:
    * public void SetName(string name)
        * Allows for easy setting of the title and name of the component.
    * public void ChangeName()
        * Changes the name of the ComponentPropertiesTabPage if the name is not already taken.
    * public void ShowRightClickMenu(MouseEventArgs e)
        * Displays the right click menu.
    * public void Remove()
        * Removes this component from its parent control.
    * private void deleteMenuItem_onClick(object sender, EventArgs e)
        * Removes this control when the "Delete" right-click option is selected.
    * private void changeNameMenuItem_onClick(object sender, EventArgs e)
        * Changes the name when the "Change Name" right-click option is clicked.

### CreatePhysicsGroupTabPage

Defines the TabPage used for providing the interface for creating new ComponentPropertiesTabPages.

* Base class:
    * System.Windows.Forms.TabPage
* Constructors:
    * CreatePhysicsGroupTabPage(PhysicsGroupsTabControl physicsGroupsTabControl, string name)
        * Initializes a new instance of the CreatePhysicsGroupTabPage class.
* Members:
    * public PhysicsGroupsTabControl parentTabControl
        * The parent PhysicsGroupsTabControl.
    * private CreatePhysicsGroupForm childForm
        * The child CreatePhysicsGroupForm.

### ComponentPropertiesForm

Defines the control used for managing the properties of a PhysicsGroup.

* Base class:
    * System.Windows.Forms.UserControl
* Constructors:
    * public ComponentPropertiesForm(ComponentPropertiesTabPage tabPage)
        * Initializes a new ComponentPropertiesForm instance.
* Members:
    * private ComponentPropertiesTabPage parentTabPage
        * The parent ComponentPropertiesTabPage.
    * private InteractionEvents interactionEvents
        * The events caused by user interaction with Inventor.
    * private SelectEvents selectEvents
        * The events triggered by object selection in Inventor.
    * public bool interactionEnabled
        * Used to determine if Inventor interaction is enabled.
* Methods:
    * public PhysicsGroupCollisionType GetCollisionType()
        * Returns the selected type of collision.
    * public int GetFriction()
        * Returns the value of the friction track bar.
    * public bool IsDynamic()
        * Returns the value of the dynamic check box.
    * public double GetMass()
        * Returns the value of the mass numeric up down.
    * private void EnableInteractionEvents()
        * Enables interaction events with Inventor.
    * private void DisableInteractionEvents()
        * Disables interaction events with Inventor.
    * private void interactionEvents_OnActivate()
        * Enables select events when interaction events are activated.
    * private void selectEvents_OnSelect(ObjectsEnumerator JustSelectedEntities, SelectionDeviceEnum SelectionDevice, Inventor.Point ModelPosition, Point2d ViewPosition, Inventor.View View)
        * Enables the "Add Selection" button when an object in Inventor is selected.
    * private void inventorSelectButton_Click(object sender, EventArgs e)
        * Enables or disables interaction events based what the current state is.
    * private void addSelectionButton_Click(object sender, EventArgs e)
        * Adds the Inventor selection to the InventorTreeView.
    * private void removeButton_Click(object sender, EventArgs e)
        * Removes the tab when the remove button is clicked.
    * private void changeNameButton_Click(object sender, EventArgs e)
        * Allows for changing the name of the PhysicsGroup.
    * private void frictionTrackBar_Scroll(object sender, EventArgs e)
        * Changes the friction label when the friction trackbar's value changes.
    * private void dynamicCheckBox_CheckedChanged(object sender, EventArgs e)
        * Enables or disables the DynamicGroupBox.

### CreatePhysicsGroupForm

Defines the control used for creating ComponentPropertiesTabPages.

* Base class:
    * System.Windows.Forms.UserControl
* Constructors:
    * public CreatePhysicsGroupForm(CreatePhysicsGroupTabPage tabPage)
        * Initializes a new instance of the CreatePhysicsGroupForm class.
* Members:
    * private CreatePhysicsGroupTabPage parentTabPage
        * The parent CreatePhysicsGroupTabPage.
* Methods:
    * private void newPhysicsButton_Click(object sender, EventArgs e)
        * Adds a ComponentPropertiesTabPage when the "Create" button is clicked.

### ExportForm

Defines the control used for exporting the field as BXDF and BXDA files.

* Base class:
    * System.Windows.Forms.UserControl
* Constructors:
    * public ExportForm()
        * Initializes a new instance of the ExportForm class.
* Methods:
    * private void browseButton_Click(object sender, EventArgs e)
        * Launches the file browser dialog window and updates the file path text box text.
    * private void exportButton_Click(object sender, EventArgs e)
        * Starts the export process when the "Export" button is pressed.

### InventorTreeView

A component derived from the TreeView component that connects with Inventor to easily read and apply data from the TreeView in Inventor.

* Base class:
    * System.Windows.Forms.TreeView.
* Constructors:
    * public InventorTreeView()
        * Initializes a new instance of the InventorTreeView class.
    * public InventorTreeView(IContainer container)
        * Initializes a new instance of the InventorTreeView class and adds it to the supplied container.
* Methods:
    * private TreeNode AddComponentChildren(ComponentOccurrence component, TreeNode node)
        * Adds children to a TreeNode based on its Inventor component correspondant.
    * private TreeNode AddComponentParents(ComponentOccurrence component, TreeNode node)
        * Adds parents to a TreeNode based on its Inventor component correspondant.
    * private TreeNode FindRootNode(TreeNode node)
        * Returns the root of a node.
    * private TreeNode GenerateFullTree(ComponentOccurrence component, TreeNode node)
        * Adds parent and child components to the given node and returns the root node.
    * public void AddComponent(ComponentOccurrence component)
        * Adds the supplied component as a node with its corresponding parents and children.
    * public void RemoveNode(string name)
        * Removes a node by the name supplied.
    * public void Reset()
        * Resets the InventorTreeView.
    * protected override void OnKeyDown(KeyEventArgs e)
        * Removes a node when [delete] is pressed.
    * protected override void OnAfterSelect(TreeViewEventArgs e)
        * When a node is selected, it's corresponding component will be selected.

### SynthesisColorTable

A component used to modify the color of the MainWindow's MenuStrip.

* Base class:
    * System.Windows.Forms.ProfessionalColorTable.
* Constructors:
    * public SynthesisColorTable()
        * Initializes a new instance of the SynthesisColorTable class.
* Members:
    * public override System.Drawing.Color MenuStripGradientBegin
        * Overrides the MenuStripGradientBegin with the background color.
    * public override System.Drawing.Color MenuStripGradientEnd
        * Overrides the MenuStripGradientEnd with the background color.
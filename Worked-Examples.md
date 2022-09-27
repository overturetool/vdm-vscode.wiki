# Overview
This page walks through a series of steps which are typical of the stages that you might go through when creating, debugging and testing a VDM project. The examples are based around the "AlarmSL" project, which is written in VDM-SL, though most of the material applies equally well to VDM++ and VDM-RT.

# Creating an Empty Workspace
Open Visual Studio Code, and if you have previously loaded any projects or workspaces, close these via the `File` menu (`Close Folder` or `Close Workspace`) so that there are no projects shown in the Explorer view.

Then choose `File > Save Workspace As...` to create a new _empty workspace_ in a file called `alarms.code-workspace` in a new folder (of any name).

# Importing Example Projects
Follow the instructions to [Import Examples](Projects-and-Workspaces#importing-a-vdm-example-project). Select the VDM-SL dialect, and import "AlarmSL" and "AlarmErrSL". When asked where to import them, select the same folder as the `alarms.code-workspace` file. You should end up with a screen like this:

![Worked Example Workspace](images/WorkedExampleWorkspace.png)

# The Outline View
Open the AlarmSL project and click on the `alarm.vdmsl` file, to open it in an Editor window. You should notice an `Outline` view in the Explorer panel (which is called the Primary Sidebar). If not, you can right-click the `...` on the Explorer title and tick the `Outline` menu entry. The outline should look like this:

![Worked Example Outline](images/WorkedExampleOutline.png)

In general, the Outline view lists the modules or classes in the open file (here `DEFAULT` because this is a flat VDM-SL file), and then within those it lists the definitions, each of which can have further detail (for example, fields of records or invariants, pre/postconditions etc). Clicking on an Outline entry navigate to that position in the Editor; double-clicking also focusses the editor window.

You can change the ordering of the Outline view using its `...` menu, though the most intuitive is probably `Position` (which orders entries by their position in the file). You may also want to enable `Follow Cursor`, which causes the highlight/expansion of the Outline to follow your current position in the Editor.

You will notice that some of the definition entries in the AlarmSL example are yellow. This is because those definitions contain type checker warnings. Similarly, definitions that contain type checking _errors_ are highlighted in red, and you can see this if you open a file within the AlarmErrSL project (which contains three deliberate errors). A number on the right of the Outline indicates the number of errors.

![Worked Example Outline](images/WorkedExampleOutline2.png)

You should also notice a line along the top of the Editor window that shows something like `AlarmSL > alarm.vdmsl > DEFAULT > ExpertToPage`. This is called the "Breadcrumbs" line and indicates the current position of the cursor in terms of the project, file, module and definition. If you don't see the Breadcrumbs line, you can enable it via the `View` menu. Like the Outline, the Breadcrumbs changes as you navigate around files. You can also click on elements of the Breadcrumbs to jump to other places, including other projects and files.

# The Problems View
The two projects that we have imported contain (between them) four warnings and three errors. These are displayed inline in the Editor view, in yellow and red respectively, and if you hover the cursor over them you can see the detail of the error message(s). But it is also convenient to have all errors listed in a separate view, so that you can go through them systematically and fix or review them.

This is what the Problems view is for. If you cannot see the Problems view, type `CTRL+SHIFT+M` or use the `View` menu.

![Problems View](images/ProblemsView.png)

Notice that there are no files open, but problems are still shown from both AlarmSL and AlarmErrSL. Clicking on each problem navigates the Editor to the file and line concerned, and the Explorer view, Outline view and Breadcrumbs will follow.

The Problems view can be filtered, by filename pattern or by text. You can also filter such that the Problems view only contains problems that are within the current Editor file, or just the errors or just warnings (click on the "funnel" icon of the filter to get a menu). You can also display Problems as a simple table rather than a structured tree (an icon on the Problems view title bar). 

# Creating a New Test Project
Projects are simply folders in Visual Studio Code, so to create a new project, you have to create a new folder and then add this folder to the workspace - these two steps can be done in one, by selecting `File > Add Folder to Workspace...` and then creating a new folder in the operating system dialog where you select a folder to add.

Once an empty folder is added to the workspace, new files can be created within it using the `New File` icon on the project title within the Explorer view. The name of the first file that you create effectively defines the VDM dialect of the project. So for example, we can create a file called `test.vdmsl` with the following source:
```
operations
  Try: nat ==> nat
  Try(n) ==
    ( IO`println(n);
      return n + 1 );
```
This also requires the `IO` library to be added to the project, which can be done via the `VDM > Add VDM Library` context menu. Select the "IO" library, which adds a `lib/IO.vdmsl` file, and then the project will typecheck cleanly.

![New Test Project](images/NewTestProject.png)

Clicking the "Launch" code lens, above the definition, will create and execute a launch configuration to test the operation:

![New Test Execution](images/NewTestExecution.png)

Or a breakpoint can be added, say on line 4, which will stop the execution if launched via the "Debug" code lens:

![New Test Breakpoint](images/NewTestBreakpoint.png)

The full power of debugging is discussed in more detail in the next section.

# Debugging AlarmSL
## Using Lenses to Start Debugging
## Setting Breakpoints

# Displaying Test Coverage

# Combinatorial Testing in AlarmSL

# Proof Obligations

# Overview
This page walks through a series of steps which are typical of the stages that you might go through when creating, debugging and testing a VDM project. The examples are based around the "AlarmSL" project, which is written in VDM-SL, though most of the material applies equally well to VDM++ and VDM-RT.

# Creating a Workspace
Open Visual Studio Code, and if you have previously loaded any projects or workspaces, close these via the `File` menu (`Close Folder` or `Close Workspace`) so that there are no projects shown in the Explorer view.

Then choose `File > Save Workspace As...` to create a new _empty workspace_ in a file called `alarms.code-workspace` in a new folder (of any name).

# Importing Example Projects
Follow the instructions to [Import Examples](Projects-and-Workspaces#importing-a-vdm-example-project). Select the VDM-SL dialect, importing "AlarmSL" and "AlarmErrSL". When asked where to import them, select the same folder as the `alarms.code-workspace` file. You should end up with a screen like this:

![Worked Example Workspace](images/WorkedExampleWorkspace.png)
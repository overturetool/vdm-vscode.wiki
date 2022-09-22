# Creating a New Project

After you have installed the VDM VSCode extension, you can create new VDM projects.

One installation of Visual Studio Code can include many different extensions, each of which may create projects in a different way. So the tool does not have a common "Create New Project" option, as you may expect. Instead, by default the tool will invite you to open an existing folder that contains project files already.

Of course you have no project to start with!  So if you click the "Explorer" icon at the top of the Activity Bar on the left, you will see the following:

![OpenFolder](https://github.com/overturetool/vdm-vscode/wiki/images/OpenFolder.png)

Note that it says "NO FOLDER OPENED" and invites you to either open one, or to clone a Git repository that may contain projects that you can open, or to import one of the VDM example projects.

To create a brand new project from scratch, you would choose "Open Folder", which will open your operating system's open file dialogue. From there, you can create a new empty folder and select it to be opened. If we call the new folder "Example", you will then see the following:

![EmptyProject](https://github.com/overturetool/vdm-vscode/wiki/images/EmptyProject.png)

You may see a dialogue asking whether you trust the authors of the folder. This can put the tool into a read-only mode for untrusted folders, but in our example we obviously trust ourselves.

Note that you now see "EXAMPLE" in the Explorer view, though there are no files in the project.

You can now add new files to your project by clicking the "New File..." icon on the title line of the project. Alternatively, you can create new folder(s) within your project first, using the "New Folder..." icon.

VDM VSCode infers the VDM dialect of your project by using the filename extension. VDM-SL project files must be called `*.vdmsl`; VDM++ project files must be called `*.vdmpp`; and VDM-RT project files must be called `*.vdmrt`.

After creating a folder and a new VDM-SL source file, the Explorer might look like this:

![EmptyModel](https://github.com/overturetool/vdm-vscode/wiki/images/EmptyModel.png)

Note that the `model.vdmsl` file is selected and open in the Editor, but naturally there is no content yet. We can now add a simple function to the source using the editor. You will notice that syntax errors are highlighted as red squiggles as you type. You can see errors listed in the "Problems View" which can be opened via the View menu (or CTRL-SHIFT-M). Type CTRL-S to save your changes. Extra type checking will be performed when a file is saved, and may result in more messages in the Problems view:

![ExampleModel](https://github.com/overturetool/vdm-vscode/wiki/images/ExampleModel.png)

# Adding Projects to a Workspace


# Requirements
-   An operating system that supports Visual Studio Code (Windows 8, 10, 11; various Linux systems; MacOS 10.11+)
-   [Visual Studio Code ≥ v. 1.49.0](https://code.visualstudio.com/download) (To use the latest version of the extension you will usually need the latest version of Visual Studio Code too)
-   [Java ≥ v. 11](https://adoptopenjdk.net/) (You **MUST** have Java installed on your system. Without Java, the VDM extension will install **but it will not function at all**).

# Installation
Installing VDM VSCode is simple. You can find it in [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=jonaskrask.vdm-vscode), or type `@id:overturetool.vdm-vscode` or simply `vdm` in the Extensions view Search box select VDM VSCode. See the [official documentation](https://code.visualstudio.com/docs/editor/extension-marketplace) for more details.

# Creating New Projects and Workspaces

After installation, you can start creating new projects and organising them into workspaces of related projects. Details of how to do this are available on the [Projects and Workspaces](Projects-and-Workspaces) page.

# Usage
The typical usage is to open a VDM file (`.vdmsl`, `.vdmpp`, or `.vdmrt`) within a folder (single VDM project) or a workspace (multiple VDM projects).
This will automatically start the language server in the background.
Some key features are mentioned below:

* [Editor Features](Editor-Features)
  - [Syntax Highlighting](Editor-Features#Syntax-Highlighting)
  - [Syntax and Type Checking](Editor-Features#Syntax-and-Type-Checking)
  - [Snippets](Editor-Features#Snippets)
  - [Smart Navigation](Editor-Features#Smart-Navigation)
  - [Code Completion](Editor-Features#Code-Completion)
* [Debugging](Interpretation-and-Debugging)
* [Coverage Reporting](Coverage)
* [Proof Obligation Generation](Proof-Obligation-Generation)
* [Combinatorial Testing](Combinatorial-Testing)
* [Dependency Graph Generation](Dependency-Graph)
* [Translation to other formats/languages](Translation)
  * [Latex](Translation#Translate-to-Latex)
  * [Word](Translation#Translate-to-Word)
  * [Java](Code-Generation#Java-Code-Generation)

[Click here](https://github.com/jonaskrask/vdm-vscode/wiki/Usage-GIFs) for an overview of how to use the features of the extension.
Or see the respective pages for each of the features.

# Settings
You can modify settings through the menu of VS Code, **File > Preferences > Settings**. 
You can also modify settings by directly editing `settings.json`. 
See the [official documentation](https://code.visualstudio.com/docs/getstarted/settings#_settings-file-locations) for the location of `settings.json`.

You can also have different settings for each project with `.vscode/settings.json` at the root of each project workspace. See an official document.

For language-specific editor settings, see the [official documentation](https://code.visualstudio.com/docs/getstarted/settings#_languagespecific-editor-settings).

[Click here](https://github.com/jonaskrask/vdm-vscode/wiki/Settings) for a detailed overview of the settings.

# Managing Projects
When you open a folder in VS Code the extension will assume that all files within that folder are part of the same project.
This means that if you want to display multiple projects in the same VS Code window you should set up a workspace.
See [here](https://code.visualstudio.com/docs/editor/multi-root-workspaces) for the official documentation.
VS Code automatically creates a workspace when you **Add Folder to Workspace**.
The extension creates a separate session for each workspace folder, however, the custom views such as Proof Obligation Generation view and Combinatorial Testing view is shared by all the sessions. 
That is, they can only display information about one project at a time.

## Import VDM Projects
It is possible to import existing example projects.
You do this by right-clicking in the "Explorer" view and selecting **VDM > Import VDM Example**.
This will display an interface that guides you through the import.

## Including Libraries
You can import libraries into your project by right-clicking on the project folder and selecting **VDM > Add VDM Library**.
This displays a window with the libraries that are available.
Some standard libraries are available per default, but you can also include your own custom libraries.
For more information see [Including Libraries](Including-Libraries).

# Web Extension
For now, only the following limited feature set is available in the web version of the extension:

* Syntax Highlighting
* Snippets

Thus, most feature contributions relate to the desktop version of the extension.
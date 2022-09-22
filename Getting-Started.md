# System Requirements
- An operating system that supports Visual Studio Code (Windows 8, 10, 11; various Linux systems; MacOS 10.11+)
- [Visual Studio Code ≥ v. 1.49.0](https://code.visualstudio.com/download) (To use the latest version of the extension you will usually need the latest version of Visual Studio Code too)
- [Java ≥ v. 11](https://adoptopenjdk.net/) (You **MUST** have Java installed on your system. Without Java, the VDM extension will install **but it will not function at all**).

# Installation
Installing VDM VSCode is simple. You can find it in [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=jonaskrask.vdm-vscode), or type `@id:overturetool.vdm-vscode` or simply `vdm` in the Extensions view Search box select VDM VSCode. See the [official documentation](https://code.visualstudio.com/docs/editor/extension-marketplace) for more details.

# Creating New Projects and Workspaces
After installation, you can start creating new projects and organising them into workspaces of related projects. You can also import projects from a large number of examples distributed with the VDM VSCode extension.

Details of how to do this are available on the [Projects and Workspaces](Projects-and-Workspaces) page.

# Developing VDM Specifications
VDM VSCode offers a complete set of features to enable you to develop and test VDM specifications. Features include:

* [Editor Features](Editor-Features)
  - [Syntax Highlighting](Editor-Features#Syntax-Highlighting)
  - [Syntax and Type Checking](Editor-Features#Syntax-and-Type-Checking)
  - [Snippets](Editor-Features#Snippets)
  - [Smart Navigation](Editor-Features#Smart-Navigation)
  - [Code Completion](Editor-Features#Code-Completion)
* [Including Libraries](Including-Libraries)
* [Changing Settings](Settings)
* [Debugging](Interpretation-and-Debugging)
* [Coverage Reporting](Coverage)
* [Proof Obligation Generation](Proof-Obligation-Generation)
* [Combinatorial Testing](Combinatorial-Testing)
* [Dependency Graph Generation](Dependency-Graph)
* [Translation to other formats/languages](Translation)
  * [Latex](Translation#Translate-to-Latex)
  * [Word](Translation#Translate-to-Word)
  * [Java](Code-Generation#Java-Code-Generation)

[Click here](Usage-GIFs) for an overview of how to use the features of the extension.
Or see the respective pages for each of the features.

# Web Extension
For now, only the following limited feature set is available in the web version of the extension:

* Syntax Highlighting
* Snippets

Thus, most feature contributions relate to the desktop version of the extension.
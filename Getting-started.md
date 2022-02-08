# Getting Started
## Requirements
-   [Visual Studio Code ≥ v. 1.49.0](https://code.visualstudio.com/download)
-   [Java ≥ v. 11](https://adoptopenjdk.net/)

## Installation
Installing VDM VSCode is simple. You can find it in [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=jonaskrask.vdm-vscode), or type `@id:jonaskrask.vdm-vscode` or simply `vdm` in the Extensions view Search box select VDM VSCode. See the [official documentation](https://code.visualstudio.com/docs/editor/extension-marketplace) for more details.

## Usage
The typical usage is to open a VDM file (`.vdmsl`, `.vdmpp`, or `.vdmrt`) within a folder (single VDM project= or a workspace (multiple VDM projects).
This will automatically start the language server in the background.
Some key features are mentioned below:

* Editor features
  * Syntax Highlighting
  * Syntax and Type Checking
  * Code Completion
  * Quick Navigation
* Debugging
* Coverage Reporting
* Proof Obligation Generation
* Combinatorial Testing
* Dependency Graph Generation
* Translation to other formats/languages
  * Latex
  * Word
  * Java


[Click here](USAGE.md) for an overview of how to use the features of the extension.

## Settings
You can modify settings through the menu of VS Code, `Preferences > Settings`. 
You can also modify settings by directly editing `settings.json`. 
See the [official documentation](https://code.visualstudio.com/docs/getstarted/settings#_settings-file-locations) for the location of `settings.json`.

You can also have different settings for each project with `.vscode/settings.json` at the root of each project workspace. See an official document.

For language-specific editor settings, see the [official documentation](https://code.visualstudio.com/docs/getstarted/settings#_languagespecific-editor-settings).

[Click here](SETTINGS.md) for a detailed overview of the settings.

## Web Extension
For now, only the following limited feature set is available in the web version of the extension:

* Syntax Highlighting
* Snippets

Thus, most feature contributions relate to the desktop version of the extension.
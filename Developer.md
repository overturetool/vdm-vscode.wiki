This page is used to write down things to remember when developing the code base for VDM VS Code. 
The idea is to make sure that the development style stays consistent with time as other collaborators are included in the development.
This is not set in stone and you are more than welcome to suggest changes, the important part is that everyone is aware of the changes.

# License
For the VDM VS Code project, we use the [GNU General Public License v3.0](https://github.com/jonaskrask/vdm-vscode/blob/development/LICENSE).
Thus, when creating a new file remember to include the SPDX License Identifier at the top of the file, like: 
~~~
// SPDX-License-Identifier: GPL-3.0-or-later
~~~

# Formatting
When developing on the extension please use the [Prettier - Code formatted](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) with the settings from `.vscode/settings.json`.
This will ensure a consistent format across all the source files of the project.

Other handy extensions to use while developing for the extension are:
- [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)
- [Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)
- [Version Lens](https://marketplace.visualstudio.com/items?itemName=pflannery.vscode-versionlens)
- [vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons)
- [VS Code CSS Theme Completions](https://marketplace.visualstudio.com/items?itemName=connor4312.css-theme-completions) (If working with styling of webviews)

# Repository Management
When developing the project please create a new branch from the `development` branch.
When you are finished with the changes, create a **pull request** with a description of the changes.
Furthermore, all commits should be bound to an issue, to keep track of the changes and the reason for them, this is done by adding the issue number to the commit message, e.g.:
~~~
git commit -m "#94 Changed client log to console output"
~~~

When creating an issue please **use the labels**, as this helps organize them.

The milestones are assigned according to the priority of an issue
- **Soon**: Scheduled for the next release
- **Soonish**: Scheduled for an upcoming release
- **Backlog**: Not currently scheduled for any release

# SLSP Development
The Specification Language Server Protocol (SLSP) protocol is meant to extend the [Language Server Protocol (LSP)](https://microsoft.github.io/language-server-protocol/specification), this means that we follow the same goal and format as they use.
Therefore, protocol types and messages should be independent of the language, such that they can apply to multiple languages.
[Here](https://github.com/microsoft/language-server-protocol/blob/main/contributing.md) is a link to the documentation from Microsoft on how to contribute to the LSP protocol, which we try to adhere to.

It takes careful consideration to not make the protocol VDM specific, but this is important as the SLSP protocol is meant as a step towards a unified protocol for all specification languages. 
More information on this can be found in our papers: [Visual Studio Code VDM Support](https://www.researchgate.net/publication/346680627_Visual_Studio_Code_VDM_Support) and [The Specification Language Server Protocol: A Proposal for Standardised LSP Extensions](https://www.researchgate.net/publication/353220633_The_Specification_Language_Server_Protocol_A_Proposal_for_Standardised_LSP_Extensions).

When adding new client features that use the SLSP protocol, please follow the software design described in the [design section](https://github.com/jonaskrask/vdm-vscode/wiki/Design#slsp-client-features).

# Release Checklist
1. Update VDMJ jars based on the `master` branch. Write to Nick to make sure that everything has been merged into `master`.
1. Check that the wiki is up-to-date (remember to update [Usage GIFs](https://github.com/jonaskrask/vdm-vscode/wiki/Usage-GIFs) and [Settings](https://github.com/jonaskrask/vdm-vscode/wiki/Settings))
1. Bump version number in `package.json`
1. Update `CHANGELOG.md`
   1. Add changes to the client from closed issues/developments
   1. Add changes from VDMJ (Ask Nick...)
1. Create a new `.vsix` file with the extension and delete the old one
   1. Run `npm install -g vsce`
   1. Run `npm run enableWebpack`
   1. Run `vsce package`
   1. Run `npm run disableWebpack`
1. Push the new `.vsix` file
1. Merge all changes that should be included in the release to the `master` branch
1. Create a release specific milestone and move the related issues
1. Create a new release on Github
   1. Create a new tag with the format `vX.Y.Z`, e.g. `v1.3.0`
   1. Target: `master`
   1. Write a description that links to the milestone and shows the highlights of that release
   1. Attach the `.vsix` file containing the extension
1. Upload the `.vsix` file to the VS Code marketplace

# Feature Matrix
| Feature                            | Overture | VDMJ/VDM VSCode |
| ---------------------------------- | -------- | --------------- |
| Syntax highlighting                | X        | X               |
| Syntax check                       | X        | X               |
| Type check                         | X        | X               |
| Evaluation                         | X        | X               |
| Debugging                          | X        | X               |
| POG                                | X        | X               |
| Combinatorial Testing              | X        | X               |
| Translate to LaTex                 | X        | X               |
| Translate to Word                  |          | X               |
| Extract VDM from Word              | X        | X               |
| Code completion                    | (x)      | (x)             |
| Template expansion                 | X        | X               |
| Standard library import            | X        | X               |
| Go-to definition                   | (x)      | X               |
| Coverage display                   | X        | X               |
| VDM to Java                        | X        | (x)             |
| VDM to XMI (UML)                   | X        |                 |
| Dependency graph generation        | X        | X               |
| VDM to Isabelle                    |          | (x)             |
| VDM Example Import                 | X        | X               |
| Real-time log viewer for VDM-RT    | X        |                 |
| Launch in VDMTools                 | X        | X               |
| FMU wrapper                        | X        |                 |
| VDM to C                           | (x)      |                 |
| VDM to LLVM                        |          |                 |
| VDM to Python                      |          |                 |

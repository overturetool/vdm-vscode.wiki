This page is used to write down things to remember when developing the code base for VDM VS Code. 
The idea is to make sure that the development style stays consistent with time as other collaborators are included in the development.
This is not set in stone and you are more than welcome to suggest changes, the important part is that everyone is aware of the changes.

# Release Checklist
1. Check that the wiki is up-to-date (remember to update [Usage GIFs](https://github.com/jonaskrask/vdm-vscode/wiki/Usage-GIFs) and [Settings](https://github.com/jonaskrask/vdm-vscode/wiki/Settings))
1. Update `CHANGELOG.md`
1. Create a new `.vsix` file with the extension and delete the old one
1. Merge all changes that should be included in the release to the `master` branch
1. Create a release specific milestone and move the related issues
1. Create a new release on Github
   1. Create a new tag with the format `vX.Y.Z`, e.g. `v1.3.0`
   1. Target: `master`
   1. Write a description that links to the milestone and shows the highlights of that release
   1. Attach the `.vsix` file containing the extension
1. Upload the `.vsix` file to the VS Code marketplace

## After Release
1. Bump version number in `package.json`

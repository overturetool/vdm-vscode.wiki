## Including and Excluding Project Files

VDM VSCode does a depth-first search for files that match the dialect of your project, i.e. `*.vdmsl`, `*.vdmpp` or `*.vdmrt`. But in some cases, you may want to exclude individual files, or folders that contain many files.

To do this, you can manually create a file called `.vscode/vdmignore` in your project, and add a list of files and folders to ignore. The filenames are relative to the project root. So for example:
```
ignoreme.vdmsl
ignoredfolder
```
That will ignore a file called `ignoreme.vdmsl` at the top level of the project, and ignore everything within a folder called `ignoredfolder`.

## Ordering Files

With extremely large specifications, the order in which modules or classes are parsed can make a big difference to the time it takes to type check the specification. The optimal order has the fewest forward references, so files early in the order should depend on as few of the others as possible, and files that follow them should only depend on definitions earlier in the order.

You can create a file called `.vscode/ordering` which contains a list of project filenames. If this file exists, then the parser will (a) only parse the files listed and (b) it will parse them in the order given. Even if the list is not optimal, or does have some forward references, creating an ordering file can still make a big performance improvement for very large projects.

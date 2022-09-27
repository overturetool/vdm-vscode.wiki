# Generation
When a VDM model is being interpreted, it is possible to automatically collect test coverage information. 
Test coverage measurements help you to see how well a given test suite exercises your VDM model.

To generate coverage information, right-click in the editor and select **VDM > Generate Coverage**. 
This generates new files with the `<filename>.covtbl` extension in the project subfolder named `.generated/coverage/coverage <date>,<time>`.

Some care is required to make sure you display coverage for the evaluations you require:

* Coverage information is reset whenever the Language Server initializes the VDM specification (eg. the start of a new execution session, the start of a one-shot execution, or when you run the `init` command in a session).
* Coverage information is recorded by the Language Server whenever expressions are evaluate with the `print` command.
* Coverage in a session is cumulative as you execute `print <expression>` commands, unless you run `init`.
* Coverage `.covtbl` files are written whenever you select the `VDM > Generate Coverage` menu item, and they contain the coverage recorded so far.
* If you use the `script` command to run a series of evaluations, coverage is reset at the start.
* You can create `covtbl` files for individual VDM source files, or the whole project.

# Visualisation
Coverage information can be visualised as an overlay on VDM project files. The overlay can be enabled and disabled by clicking the `Coverage Overlay` button available at the top of the screen:

![Coverage Button](images/CoverageButton.png)

The overlay is enabled and disabled across all open editors. If there is no coverage available for a given project with a VDM file visible in an editor when enabling the overlay a prompt to generate coverage will appear. Alternatively, new coverage information can be generated as described above.

![Coverage Overlay](images/CoverageOverlay.png)

By default, the overlay uses the latest coverage information. However, by changing the relevant setting (detailed below) the user can instead be prompted to choose which coverage information to use.

There are some options available for the coverage display, that can be found at `Settings > Extensions > VDM VSCode > Other`, they are: 
| Setting | Description | Default Value |
| ------- | ----------- | ------------- |
| Overlay Latest Coverage | **Enabled:** The latest generated coverage information is utilised for overlaying. **Disabled:** Choose which coverage information should be used for overlaying | Enabled (true) |
| Use Heatmap Colouring | **Enabled:** The number of hits (larger than zero) for a section corresponds to a brighter green. **Disabled:** All sections with any number of hits (larger than zero) are coloured the same green | Enabled (true) |

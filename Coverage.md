When a VDM model is being interpreted, it is possible to automatically collect test coverage information. 
Test coverage measurements help you to see how well a given test suite exercises your VDM model.
Before generating coverage, there is one prerequisite, you have to run or debug the VDM model.

In order to display the collection of test coverage data, right-click in the editor and select **VDM > Generate Coverage**. 
This generates new files with the `.covtbl` extension in the project subfolder named `.generated/coverage`.

INFO ABOUT THE TOGGLE DISPLAY

There are some options available for the coverage display, that can be found at **File > Preferences > Settings**, they are: 
| Setting | Description | Default Value |
| ------- | ----------- | ------------- |
| Overlay Latest Coverage | **Enabled:** The latest generated coverage information is utilised for overlaying. 

**Disabled:** Choose which coverage information should be used for overlaying | Enabled (true) |
| Use Heatmap Colouring | **Enabled:** The number of hits (larger than zero) for a section corresponds to a brighter green. 

**Disabled:** All sections with any number of hits (larger than zero) are coloured the same green | Enabled (true) |
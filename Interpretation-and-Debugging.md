# Starting the Interpreter
As long as you use the executable subset of VDM, you can test your specifications by running them in an interpreter, which will also allow you to debug them. To start the interpreter, click on the `Run & Debug` icon on the activity bar (or type CTRL-SHIFT-D). If you have not run any projects in your workspace before, you will see a page like this.

![Debugging Start](images/DebuggingStart.png)

# Launch and Debug Lenses
To make execution and debugging easy using the extension we have added code lenses for all public operations and functions.
These are shown above their respective definitions.
When pressing `Launch` or `Debug` a launch configuration is generated and launched immediately.
If the operation/function has parameters you will be prompted to input these, the same applies if the class that the operation belongs to has a constructor that takes parameters. 

**Example of a lens-generated launch configuration**
~~~
{
  "name": "Lens config: Debug Test1`Run",
  "type": "vdm",
  "request": "launch",
  "noDebug": false,
  "defaultName": "Test1",
  "command": "p new Test1().Run()"
}
~~~

Notice that the `name` starts with `Lens config:` if you remove this the launch configuration will not be overwritten the next time you activate a lens.

# Launch Configurations
To execute or debug a VDM model, you must first create a launch configuration. 
You can write these yourself or use the built-in helping functions to create them.
To do this, follow the instructions below.

1. Right-click in the active window to display the different available options
2. Click on ‘Add VDM Run Configuration’
3. Write your input entry point module (e.g. `Test1`)
4. Write your input entry point function or operation (e.g. `Run()` with no arguments)

Finally, you can see the newly created configuration in the file `.vscode/launch.json` with a structure similar to the lens-generated launch configuration shown above.

# Default Entries
- **Name**: Name of the launch configuration which is displayed in the debug tab.
- **Type**: Type of launch configuration. Should always be `"vdm"`.
- **Request**: Request type. Should always be `"launch"`.
- **No Debug**: An optional flag to disable debugging. If enabled (true), breakpoints etc. is disabled.
- **Default Name**: The default module/class name to use if not specified in the command.
- **Command**: The command to execute in the VDMJ interpreter. If empty the interpreter console is launched.

## Additional entries
A number of additional entries can be added to the launch configuration as needed. These are:
- **Trace**: Enables logging of the Debug Adapter Protocol.
- **Remote control**: Delegates the control of the interpreter, thus the remote controller is in charge of the execution or debug session.
- **Settings**: Grouping of entries described below.

### The settings entry
This entry is a grouping of a number of settings entries.

Run-time checks that can be enabled/disabled when executing or debugging the specification (enabled by default):
- **Dynamic type checks**: Continuously type check values. If disabled you may get internal Java errors (null pointer or class cast exceptions typically) rather than nice clean VDM type errors about mismatched types.
- **Invariant checks**: Continuously check both state and type invariants. Note that this option
can only be disabled if dynamic type checking is also disabled.
- **Precondition checks**: Continuously check pre-conditions for all functions and operations. 
- **Postcondition checks**: Continuously check post-conditions for all functions and operations.
- **Measure checks**: Continuously check recursive functions, for which a measure function has been defined.

Other settings:
- **Precision**: Sets the precision level if using high precision (ignored for regular precision).
- **Enable logging**: Enables or disables logging of real-time events when execution VDM-RT specification (ignored for VDM-SL and VDM++).

Following is an example of the settings entry with all sub-entries:
~~~
"settings": {
  "dynamicTypeChecks": true,
  "invariantsChecks": true,
  "preConditionChecks": true,
  "postConditionChecks": true,
  "measureChecks": true,
  "enableLogging": false,
  "precision": 100
}
~~~
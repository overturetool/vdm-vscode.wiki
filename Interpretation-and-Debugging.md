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
- **trace**: Enables logging of the Debug Adapter Protocol.
- **remoteControl**: Delegates the control of the interpreter, thus the remote controller is in charge of the execution or debug session.
- **settings**: Grouping of run-time checks, real-time logging and precision level entries.

### The settings entry
There are several run-time checks that can be enabled/disabled when executing or debugging the specification. 
By default, all run-time checks are enabled (true).
The different run-time checks that can be performed are:

- **Dynamic type checks**: Continuously type check values. If disabled you may get internal Java errors (null pointer or class cast exceptions typically) rather than nice clean VDM type errors about mismatched types.
- **Invariant checks**: Continuously check both state and type invariants. Note that this option
can only be disabled if dynamic type checking is also disabled.
- **Precondition checks**: Continuously check pre-conditions for all functions and operations. 
- **Postcondition checks**: Continuously check post-conditions for all functions and operations.
- **Measure checks**: Continuously check recursive functions, for which a measure function has been defined.

In addition to the run-time checks the settings entry has the following sub-entries:
- **precision**: Sets the precision level if using high precision (ignored for regular precision).
- **enable logging**: Enables or disables logging of real-time events when execution VDM-RT specification (ignored for VDM-SL and VDM++).

Following is an example of the settings entry with default sub-entry values:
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
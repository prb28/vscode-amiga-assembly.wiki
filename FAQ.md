## Disable FS-UAE mouse capture
To disable the mouse capture by FS-UAE add the launch option (_.vscode/launch.json_):
```
{
    "configurations": [
        {
            "type": "fs-uae",
            ...
            "options": [
                ...
                "--automatic_input_grab=0"
            ],
            ...
        }
    }
}
```
## The debugger does not hit a breakpoint
Please verify:
- You have at least a 0.7 version extension installed
- FS-UAE is a [custom build](External-tools) with the remote debugger (try with the [prebuilt binaries](Prebuilt-binaries)).

## The copper debugger does not stop in each line
This is due to the way fs-uae deals with the copper emulation.

## The copper breakpoint is hit on a wrong line
This is due to the way fs-uae deals with the copper emulation.

## The message "Build aborted: there are compile errors" appears, what's happening ?
Go to the "output" tab (menu: view/Output), if you select "Amiga Assembly" in the combo (in the Output tab view) you will see all the errors from vasm / vlink.

## The breakpoints are not resolved
If you use a binary compiled from files in another workspace directory, the debug info may point to an unknown path. In this case, you'll have to set the replacement expressions in the launch configuration.
```
    "configurations": [
        {
            "type": "fs-uae",
...
            "sourceFileMap": {
                "my/old/path": "my/new/path/"
            }
...
        },
    ]
````

## Gray screen and the debugger does not start
The first section of the executable must be a code section. Please verify that the first object added to vlink contains your entry point. You may try some vlink options like ```-mrel``` to automatically merge sections, when there are PC-relative references between them.
```
    "amiga-assembly.vlink": {
        "enabled": true,
...
        "options": [
...
            "-mrel"
        ]
    }
}
```
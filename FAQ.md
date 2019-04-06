## Disable FS-UAE mouse capture
To disable de mouse capture by FS-UAE add the launch option (_.vscode/launch.json_):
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

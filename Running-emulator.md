_new in version 0.7.0_
## Prerequisites
Install FS-UAE or at least get the [binary file](External-tools).

## Prepare the workspace
Follow [this wiki page](Prepare-emulator)

## Create a launch configuration and run !
![Configure launch](images/run.gif)

## Settings
The RUN configuration will start the emulator with a configuration.

The program must in set in the Statup-Sequence file if you want it to start with the emulator.

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "fs-uae-run",
            "request": "launch",
            "name": "LINUX Run",
            "trace": false,
            "buildWorkspace": true,
            "emulator": "${workspaceFolder}/bin/debian9_x64/fs-uae",
            "emulatorWorkingDir": ".",
            "options": [
                "--chip_memory=1024",
                "--hard_drive_0=${workspaceFolder}/fs-uae/hd0",
                "--joystick_port_1=none",
                "--amiga_model=A1200",
                "--slow_memory=1792",
                "--remote_debugger=200",
                "--use_remote_debugger=true",
                "--automatic_input_grab=0"
            ]
        }
    ]
}
```

|option|description|
| ---|--- |
|type| 'fs-uae-run' for the fs-uae emulator|
|request| type of debugging method must be 'launch'|
|name| Name of the configuration|
|trace| If true logs will be added to the output console|
|emulatorWorkingDir| Working dir for the emulator run|
|buildWorkspace| If true the workspace will be built before the run|
|emulator| File (with path) to the emulator binary|
|options| Options to send to the emulator (see fs-uae options)|

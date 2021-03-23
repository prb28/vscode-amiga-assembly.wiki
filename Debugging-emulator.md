_new in version 0.7.0_
## Prerequisites
- Build FS-UAE **version with remote debug** or at least get the [binary file](External-tools).
- Or Build WinUAE **version with remote debug** or at least get the [binary file](External-tools).

## Prepare the workspace
Follow [this wiki page](Prepare-emulator)

## Create a debug configuration and debug !
![Launch Debug](images/debug.gif)

## Copper debugging
_new in version 0.14.0_

You may debug the copper list like a normal assembly program and add breakpoints. Some fs-uae internals make the stepping jump over some lines, and the breakpoints may be hit after the selected line.

## Debugger commands
- '$' is used for the address of a symbol
- '#' is used for the address pointed by a symbol

### Memory dump
- **m** _address_, _size_[, _wordSizeInBytes_, _rowSizeInWords_, _ab_] with  _a_: show ascii output, _b_: show bytes output

    example: `m $5c50,10,2,4`

- **m** $|#{_register_|_symbol_}, _size_[, _wordSizeInBytes_, _rowSizeInWords_]

    example: `m ${mycopperlabel},10,2,4`

### Disassembled Memory

- **m** _address_|$|#{_register_|_symbol_},_size_,**d**

    example: `m ${pc},10,d`

----
#### Example
if `copperlist` is a symbol indicating address $1fc (after program load) and containing value $5f0.
```assembly
copperlist:   DC.L        $5f0
```
There is different ways to set the starting address of a memory dump:
- using the memory address: m 01fc,300, 2, 5 will dump starting at $01fc
- starting with `${copperlist}`: will dump using starting at `copperlist` address (position of the symbol in memory) -> $1fc
- starting with `#{copperlist}`: will dump using starting at copperlist value (value of the `copperlist` symbol in memory -> $5f0

To have the memory grouped by 2 bytes with 5 groups by line:
```
m #{copperlist},300, 2, 5
```
This will display:
```
>01fc 0000 0100 0200 0180 | .ü........
     00005850:01fc 0000 0100 0200 0180 | .ü........
     0000585a:0349 2b07 fffe 0180 056c | .I+.ÿþ...l
     00005864:2c07 fffe 0180 0113 8007 | ,.ÿþ......
```
----
#### The memory dumps commands can be added to the WATCH view
It will display the updates in real time

![Debug screenshot](images/debug_screenshot.png)


### Set Memory

- **M** _address_=_bytes_
    example: `M $5c50=0ff534`

- **M** ${_register_|_symbol_}=_bytes_
    example: `M ${mycopperlabel}=0ff534`


## Settings

The debugger communicates with the emulator with tcp/ip socket.

### Example for FS-UAE run

#### After version 0.22
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "fs-uae",
            "request": "launch",
            "name": "LINUX Debug",
            "stopOnEntry": true,
            "serverName": "localhost",
            "serverPort": 6860,
            "trace": false,
            "startEmulator": true,
            "emulator": "${workspaceFolder}/bin/fs-uae",
            "program": "${workspaceFolder}/uae/dh0/gencop",
            "options": [
                "--chip_memory=1024",
                "--hard_drive_0=${workspaceFolder}/uae/dh0",
                "--joystick_port_1=none",
                "--amiga_model=A1200",
                "--slow_memory=1792",
                "--remote_debugger=200",
                "--use_remote_debugger=true",
                "--automatic_input_grab=0"
            ],
            "sourceFileMap": {
                "Path/in/the/binary": "path/in/the/filesystem"
            },
            "rootSourceFileMap": [
                "my/other/source/path"
            ],
            "emulatorWorkingDir": ".",
            "preLaunchTask": "amigaassembly: build"
        },
        {
            "type": "winuae",
            "request": "launch",
            "name": "WinUAE Debug",
            "stopOnEntry": false,
            "serverName": "localhost",
            "serverPort": 2345,
            "startEmulator": true,
            "trace": false,
            "exceptionMask": 8188,
            "emulatorStartDelay": 1500,
            "emulator": "${workspaceFolder}/bin/winuae.exe",
            "emulatorWorkingDir": "${workspaceFolder}/bin",
            "program": "${workspaceFolder}/uae/dh0/gencop",
            "options": [
                "-s",
                "quickstart=a500,1",
                "-s",
                "filesystem=rw,dh0:${workspaceFolder}\\uae\\dh0",
                "-s",
                "debugging_trigger=SYS:gencop",
                "-s",
                "debugging_features=gdbserver"
            ],
            "preLaunchTask": "amigaassembly: build"
        }
    ]
}
```

#### Before version 0.21
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "fs-uae",
            "request": "launch",
            "name": "LINUX Debug",
            "stopOnEntry": true,
            "serverName": "localhost",
            "serverPort": 6860,
            "trace": false,
            "startEmulator": true,
            "buildWorkspace": true,
            "emulator": "${workspaceFolder}/bin/fs-uae",
            "program": "${workspaceFolder}/uae/dh0/gencop",
            "options": [
                "--chip_memory=1024",
                "--hard_drive_0=${workspaceFolder}/uae/dh0",
                "--joystick_port_1=none",
                "--amiga_model=A1200",
                "--slow_memory=1792",
                "--remote_debugger=200",
                "--use_remote_debugger=true",
                "--automatic_input_grab=0"
            ],
            "sourceFileMap": {
                "Path/in/the/binary": "path/in/the/filesystem"
            },
            "rootSourceFileMap": [
                "my/other/source/path"
            ],
            "emulatorWorkingDir": "."
        },
        {
            "type": "winuae",
            "request": "launch",
            "name": "WinUAE Debug",
            "buildWorkspace": true,
            "stopOnEntry": false,
            "serverName": "localhost",
            "serverPort": 2345,
            "startEmulator": true,
            "trace": false,
            "exceptionMask": 8188,
            "emulatorStartDelay": 1500,
            "emulator": "${workspaceFolder}/bin/winuae.exe",
            "emulatorWorkingDir": "${workspaceFolder}/bin",
            "program": "${workspaceFolder}/uae/dh0/gencop",
            "options": [
                "-s",
                "quickstart=a500,1",
                "-s",
                "filesystem=rw,dh0:${workspaceFolder}\\uae\\dh0",
                "-s",
                "debugging_trigger=SYS:gencop",
                "-s",
                "debugging_features=gdbserver"
            ]
        }
    ]
}
```

|option|description|
| ---|--- |
|type| 'fs-uae' for the fs-uae emulator|
|request| type of debugging method must be 'launch'|
|name| Name of the configuration|
|stopOnEntry| If true the program will stop on the first instruction|
|serverName| Name of the server containing the fs-uae emulator |
|serverPort| Socket port number opened for debug by the emulator|
|trace| If true logs will be added to the output console (communication protocol)|
|startEmulator| If true the emulator is started (false is use to debug the fs-uae emulator) |
|emulatorWorkingDir| Working dir for the emulator run|
|buildWorkspace| If true the workspace will be built before the run  __deleted in version 0.22.0__|
|emulator| File (with path) to the emulator binary|
|program| Program file to launch|
|sourceFileMap| Sources paths replacements (useful if the build was done in a another directory)|
|rootSourceFileMap| _new in version 0.17.0_ Additional paths for sources|
|options| Options to send to the emulator (see fs-uae options)|
|exceptionMask| _new in version 0.21_ Binary mask to trigger exceptions catch during debug (see table below)|
|emulatorStartDelay| _new in version 0.21_ Delay before starting the emulator|
|preLaunchTask| _new in version 0.22_ (replacement of buildWorkspace) : Set to "amigaassembly: build" to build the workspace before launch|


### Traps (68000 Exception Vector Numbers - [source](https://wiki.amigaos.net/wiki/Exec_Tasks#Task_Exceptions))

|Bit|description|
| ---|--- |
|2|Bus error 	access of nonexistent memory|
|3|Address error 	long/word access of odd address (68000)|
|4|Illegal instruction 	illegal opcode (other than Axxx or Fxxx)|
|5|Zero divide 	processor division by zero|
|6|CHK instruction 	register bounds error trap by CHK|
|7|TRAPV instruction 	overflow error trap by TRAPV|
|8|Privilege violation 	user execution of supervisor opcode|
|9|Trace 	status register TRACE bit trap|
|10|Line 1010 emulator 	execution of opcode beginning with $A|
|11|Line 1111 emulator 	execution of opcode beginning with $F|
|32-47|Trap instructions 	TRAP N instruction where N = 0 to 15|

## WinUAE configuration details

WinUAE runtime configuration is the concatenation of two things : the `bin\default.uae` file and the `vscode\launch.json` options.
- Example of default.uae :
```ini
use_gui=no
win32.start_not_captured=yes
win32.nonotificationicon=yes
boot_rom_uae=min
cpu_cycle_exact=true
cpu_memory_cycle_exact=true
blitter_cycle_exact=true
cycle_exact=true
input.config=1
input.1.keyboard.0.friendlyname=WinUAE keyboard
input.1.keyboard.0.name=NULLKEYBOARD
input.1.keyboard.0.empty=false
input.1.keyboard.0.disabled=false
input.1.keyboard.0.button.41.GRAVE=SPC_SINGLESTEP.0
input.1.keyboard.0.button.201.PREV=SPC_WARP.0
```

All these options can be mixed and a better comprehension of [WinUAE](https://www.winuae.net/) can be useful.
## Prepare the workspace and build the program
Follow [this wiki page](Prepare-workspace) and the [build wiki page](Building)

## Create a debug configuration and debug !
![Launch Debug](images/debug.gif)

## Choose the Amiga to emulate

Run the command **Amiga Assembly: Configure the Amiga machine** (F1): click the Amiga 500, 500+, 600, 1200, 3000, 4000 or CD32, check its expansions, choose the Kickstart ROM, and **Save**. It is written in `launch.json` (`"machine": { "model": "A1200" }`), and the same setting works with all the emulators. See [Choose the Amiga machine](Amiga-machine).

## Profile the program, and look inside the Amiga

During a debug session, run the command **Amiga Assembly: Profile a frame** (F1, or the flame icon in the debug toolbar) to see where the time of a frame goes. In the profile, click **Inside the Amiga** to see what the CPU, the blitter, the Copper and the DMA do at the same time.

See the [Profiler](Profiler) page. The official WinUAE (`winuae6`) has no profiler.

## Copper debugging

To pause the copper instead of the CPU, use the pause button on the line `copper` of the call stack.

You may debug the copper list like a normal assembly program and add breakpoints. Some fs-uae internals make the stepping jump over some lines, and the breakpoints may be hit after the selected line.

![Debugging copper](images/debugcopper.gif)

## Change the type of variables display

You may change the format used to display of the variables.

![Variables display](images/variablesdisplay.gif)

## Add a memory watch breakpoint on WinUAE

You may add a breakpoint on memory read, write or read/write access.
The address used is the symbol location or the address pointed by a register. An input field will help you to set the size of the memory location watched.

![Watch breakpoint](images/watchbreakpoint.gif)

## Add a conditional breakpoint

Right click on the line where you want to set the breakpoint and select 'Add conditional breakpoint...'. You can also create log points from this menu.

![conditional breakpoint 1](images/condbp1.png)

Enter an expression to be evaluated to determine whether the breakpoint should apply. This can include register names, symbols and standard operators. Numbers can be decimal (default), hex ($ or 0x), binary (% or 0b) or octal (@ or 0o).

![conditional breakpoint 2](images/condbp2.png)

Execution will stop when the condition is met.

![conditional breakpoint 3](images/condbp3.png)

## Add a logpoint

Logpoints are like breakpoints, but they output text instead of stopping the program, a bit like doing print debugging using console.log etc. The text can include expressions:

![Logpoint 1](images/logpoint1.png)

You can see the output in the debug console:

![Logpoint 2](images/logpoint2.png)

## Memory edition
Memory can be edited from the addresses in the variables.
![Edit Memory](images/memoryedit.gif)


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

Symbols addresses will be dumped in the hover or can be added to the watch view. Adding an address register to the watch view will dump the contents.
![Debug screenshot](images/addwatch.gif)

These dumps can be customized in the settings
|setting|description|
| ---|--- |
|Display › Memory Format: Hover| Default format 'm ${symbol},24,2,4' for a memory dump in hover ('symbol' is replaced)|
|Display › Memory Format: Watch| Default format 'm ${symbol},104,2,4' for a memory dump in watch ('symbol' is replaced)|

### Set Memory

- **M** _address_=_bytes_
    example: `M $5c50=0ff534`

- **M** ${_register_|_symbol_}=_bytes_
    example: `M ${mycopperlabel}=0ff534`


## Launch configurations

The debugger communicates with the emulator with tcp/ip socket.

### Example for FS-UAE

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "amiga-assembly",
            "request": "launch",
            "name": "FS-UAE Debug",
            "stopOnEntry": true,
            "trace": true,
            "program": "${workspaceFolder}/uae/dh0/gencop",
            "remoteProgram": "SYS:gencop",
            "emulatorType": "fs-uae",
            "emulatorArgs": [
                "--hard_drive_0=${workspaceFolder}/uae/dh0",
            ],
            "preLaunchTask": "amigaassembly: build"
        }
    ]
}
```

### Example for WinUAE

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "amiga-assembly",
            "request": "launch",
            "name": "WinUAE Debug",
            "stopOnEntry": true,
            "program": "${workspaceFolder}/uae/dh0/gencop",
            "remoteProgram": "SYS:gencop",
            "emulatorType": "winuae",
            "emulatorArgs": [
                "-s",
                "quickstart=a1200,1",
                "-r",
                "C:/Users/paulr/workspace/amiga/kickstarts/Kickstart3.1.rom",
                "-s",
                "filesystem=rw,dh0:${workspaceFolder}/uae/dh0",
            ],
            "preLaunchTask": "amigaassembly: build"
        }
    ]
}
```
### Parameters

|option|description|
| ---|--- |
|type| type if debug server: 'amiga-assembly'|
|request| type of debugging method must be 'launch'|
|name| Name of the configuration|
|stopOnEntry| If true the program will stop on the first instruction|
|serverName| Name of the server containing the fs-uae emulator |
|serverPort| Socket port number opened for debug by the emulator|
|trace| If true logs will be added to the output console (communication protocol)|
|emulatorType|  Type of the emulator : 'winuae', 'fs-uae', 'winuae6' (see [Debugging with WinUAE 6.1](#debugging-with-winuae-61-or-later)) or 'copperline'|
|emulatorBin|  Path of the emulator executable. Optional for 'winuae' and 'fs-uae' (bundled versions), required for 'winuae6'|
|program| Local path of target Amiga binary. Optional with `floppy`|
|floppy| Local path of a disk image to boot from, see [Debugging a floppy](#debugging-a-floppy-trackloader)|
|segments| With `floppy` and `program`: addresses of the hunks of the program, such as `["0x40000"]`|
|entryPoint| With `floppy`: address of the first instruction of the program, where `stopOnEntry` stops. Default: the first of `segments`, or the boot block without a `program`|
|remoteProgram| Remote path of target Amiga binary|
|sourceFileMap| Sources paths replacements (useful if the build was done in a another directory)|
|rootSourceFileMap|  Additional paths for sources|
|emulatorArgs| Options to send to the emulator (see fs-uae options)|
|exceptionMask|  Binary mask to trigger exceptions catch during debug (see table below). 0: no exception is caught|
|emulatorStartDelay|  Delay before starting the emulator|
|noDebug| Run without debugging |
|preLaunchTask|  (replacement of buildWorkspace) : Set to "amigaassembly: build" to build the workspace before launch|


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

WinUAE runtime configuration is the concatenation of two things : the `${config:amiga-assembly.binDir}/default.uae` file and the `.vscode/launch.json` options.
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

## Other debug features
### Custom registers in variables

We now list the values of the Amiga hardware registers in the variables panel. It splits them into fields to describe each bit-range and group related registers where appropriate.

![Custom registers screenshot](images/customregvar.png)

### Additional formats visualization for variables, including signed and size variants

This gives you additional views of formatted variable values.

![Additional formats visualization screenshot](images/varformat.png)

### Label offset annotations for address registers

This displays the offset from a label in your source code alongside address registers where possible.

![Label offset annotations screenshot](images/labeloffsetannot.png)

## Debugging a floppy (trackloader)

From extension 1.10.2, the debugger can start the Amiga from an ADF disk image whose program is loaded by its own boot block, without AmigaDOS, as many games and demos do. It works with the bundled WinUAE and FS-UAE, and with [WinUAE 6.1](#debugging-with-winuae-61-or-later). For Copperline, see [its page](Copperline#debug-a-floppy).

### Without the sources

Only the disk is needed:

```json
{
    "type": "amiga-assembly",
    "request": "launch",
    "name": "Debug a floppy",
    "emulatorType": "winuae",
    "machine": { "model": "A500" },
    "floppy": "${workspaceFolder}/build/disk.adf",
    "stopOnEntry": true
}
```

- With `stopOnEntry`, the debugger stops at the first instruction of the boot block, wherever the Kickstart loads it.
- With `"entryPoint": "0x40000"`, it stops at this address instead, for example when the game is loaded.
- Without `stopOnEntry`, the program runs until you click **Pause**.

The code is shown disassembled in a `.dbgasm` file, with the address and the bytes of each instruction. You can step in it and set breakpoints in its margin. The **Disassembly View** of VS Code can also be used: right click in the editor or in the call stack, then **Open Disassembly View**.

### With the sources

Add the program with its symbols, and the address where the boot block loads it:

```json
{
    "type": "amiga-assembly",
    "request": "launch",
    "name": "Debug my trackloader",
    "emulatorType": "winuae",
    "machine": { "model": "A500" },
    "program": "${workspaceFolder}/build/game",
    "floppy": "${workspaceFolder}/build/disk.adf",
    "segments": ["0x40000"],
    "stopOnEntry": true,
    "preLaunchTask": "trackloader: create ADF"
}
```

- `program` is not run: it only gives the symbols and the source lines. It must be a hunk executable linked from the same objects as the binary written on the disk, and assembled with `-linedebug`.
- `segments` has one address for each hunk of `program`, in the same order. With the vlink option `-mall` there is a single hunk, so a single address.
- The breakpoints can be set before the start.

The [example workspace](Example-workspace#start-it-from-a-floppy) has a complete example. To write the binary on the disk, see `rawFiles` in [ADF disk file](ADFTools).

### Good to know

- **A step over a call that does not return** (the jump to the game, a menu that waits for a choice) does not end by itself: use **Step Into**, a breakpoint, or **Pause**.
- **A step over `DoIO` takes some seconds**: the disk is read at the speed of a real drive.
- **Some programs cause an exception on purpose**, to detect the CPU: add `"exceptionMask": 0` to not stop there.
- The exceptions are caught only from the entry point, because the ROM causes some during the boot.
- **Restart** is not available: stop the session and start a new one.
- The [profiler](Profiler) needs a `program`.

## Debugging with WinUAE 6.1 or later

The official [WinUAE](https://www.winuae.net/), from version 6.1, has its own GDB server and is **multi-platform: it runs on Windows, Linux and macOS**. The extension can debug with it directly, no patched emulator is needed. It is not bundled with the extension: install it first, then set `emulatorType` to `"winuae6"` and `emulatorBin` to the path of WinUAE.

### Example launch.json configuration

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "amiga-assembly",
            "request": "launch",
            "name": "WinUAE 6.1 Debug",
            "stopOnEntry": true,
            "program": "${workspaceFolder}/uae/dh0/gencop",
            "remoteProgram": "SYS:gencop",
            "emulatorType": "winuae6",
            // Path of WinUAE 6.1 or later: see the table below for your platform
            "emulatorBin": "C:/Program Files/WinUAE/winuae64.exe",
            "emulatorArgs": [
                "-s",
                "quickstart=a500,1",
                "-s",
                "filesystem=rw,dh0:${workspaceFolder}/uae/dh0"
            ],
            "preLaunchTask": "amigaassembly: build"
        }
    ]
}
```

The same configuration is proposed by **Amiga-Assembly: WinUAE 6.1 Debug** in the **Add Configuration...** menu of `launch.json`. `emulatorArgs` takes the usual WinUAE options (`-s option=value`, `-r kickstart.rom`, `-config file.uae`...). Without a Kickstart ROM WinUAE uses its built-in AROS ROM. `use_gui=no` and the GDB server options are added by the extension.

### Default installation paths and `emulatorBin` value

|Platform|Default installation|`emulatorBin` value|
| ---|--- |--- |
|Windows|The installer puts WinUAE in `C:\Program Files\WinUAE`|`"C:/Program Files/WinUAE/winuae64.exe"` (`winuae.exe` for the 32-bit version)|
|macOS|Drag `WinUAE.app` from the `.dmg` to the `Applications` folder: `/Applications/WinUAE.app`|`"/Applications/WinUAE.app"`: the extension finds the executable inside the application bundle (`Contents/MacOS/winuae`)|
|Linux|An AppImage, which needs no installation: download `WinUAE-<version>-x86_64.AppImage`, make it executable (`chmod +x`) and keep it for example in `~/Applications`|`"${userHome}/Applications/WinUAE-6.1.0-x86_64.AppImage"`|

Notes:
- In `launch.json`, Windows paths can use forward slashes, or doubled backslashes (`"C:\\Program Files\\WinUAE\\winuae64.exe"`).
- `~` is not expanded in `launch.json`: use `${userHome}` (or `${env:HOME}`) instead.
- On Linux, the AppImage needs FUSE (`libfuse2` on most distributions). If you built WinUAE from its sources, set `emulatorBin` to the `winuae` executable you built.
- To share a configuration between platforms, the platform-specific properties of VS Code can be used:

```json
"emulatorType": "winuae6",
"windows": { "emulatorBin": "C:/Program Files/WinUAE/winuae64.exe" },
"osx": { "emulatorBin": "/Applications/WinUAE.app" },
"linux": { "emulatorBin": "${userHome}/Applications/WinUAE-6.1.0-x86_64.AppImage" },
```

### Attaching to a running WinUAE

The debugger can also attach to a WinUAE 6.1 already running, for example started by hand or with your own configuration file. Start WinUAE with its GDB server enabled:

```sh
winuae64.exe -s use_gui=no -s debugging_features=gdbserver -s gdb_port=2345 -s filesystem=rw,dh0:<path of your workspace>/uae/dh0
```

`use_gui=no` is needed: otherwise WinUAE opens its settings window and does not mount the `dh0:` directory given on the command line. The example workspace has a task **Start WinUAE 6.1 with GDB server** that builds the program and starts WinUAE this way.

Then use an `attach` configuration, proposed by **Amiga-Assembly: WinUAE 6.1 Attach** in the **Add Configuration...** menu of `launch.json`:

```json
{
    "type": "amiga-assembly",
    "request": "attach",
    "name": "WinUAE 6.1 Attach",
    "stopOnEntry": true,
    "program": "${workspaceFolder}/uae/dh0/gencop",
    "emulatorType": "winuae6",
    "serverName": "localhost",
    "serverPort": 2345
}
```

- `serverPort` must be the `gdb_port` of WinUAE. `emulatorBin` is not needed: the extension does not start the emulator.
- The program is found by its name (the file name of `program`, or `remoteProgram` if set) in the AmigaDOS processes:
  - if it is already running, the debugger attaches to it. With `stopOnEntry` it stops where the CPU was at the connection, not at the entry point;
  - otherwise the debugger waits for it to be started in the Amiga (from the shell, the Workbench or the startup-sequence) and stops at its entry point.
- The program must be the same build as the local `program` file, which gives the symbols and the source lines.
- Restart is not available, and the debug session ends when WinUAE is closed or the Amiga is reset.

### Differences with the bundled emulators

- The [profiler](Profiler) is not available.
- The copper thread and the trace frames are not available. The callers in the call stack are guessed from the return addresses found on the stack.
- The exceptions are described with the instruction, the address and the access that caused them.
- The `$` prefix in the debug console sends a [monitor command](https://github.com/tonioni/WinUAE/blob/master/README_unix.md#winuae-monitor-commands) to WinUAE, for example `$tasks`.
- The debug session ends when the Amiga is reset.

## Debugging with Copperline

Besides FS-UAE and WinUAE, programs can be run and debugged with the [Copperline](https://github.com/CopperlineHQ/Copperline) emulator by setting `emulatorType: "copperline"` in an `amiga-assembly` launch or attach configuration. It needs no Kickstart ROM or prepared hard drive to get started, and supports source breakpoints, stepping, registers, custom-chip state and reverse stepping.

See the [Copperline](Copperline) page for the launch and attach configurations, the available settings and the differences with the UAE-based debuggers.

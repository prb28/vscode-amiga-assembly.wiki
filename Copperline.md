# Debugging with Copperline

[Copperline](https://github.com/CopperlineHQ/Copperline) can run and debug your
Amiga executable directly. Install Copperline and put `copperline-ctl` and
`copperline` on your PATH, then select **Amiga-Assembly: Copperline Debug** in
`launch.json`'s **Add Configuration** menu:

```json
{
    "type": "amiga-assembly",
    "request": "launch",
    "name": "Copperline Debug",
    "emulatorType": "copperline",
    "program": "${workspaceFolder}/uae/dh0/myprogram",
    "stopOnEntry": true,
    "copperlineOptions": {
        "factory": true
    },
    "preLaunchTask": "amigaassembly: build"
}
```

F5 builds the program, opens Copperline and stops at its first instruction.
The bundled AROS ROM is enough to get started; you do not need a Kickstart ROM
or a prepared UAE hard drive. `program` is the local hunk executable produced
by your build task. Adjust its path and `preLaunchTask` for your project.
Build assembly with vasm's `-linedebug` option to get source breakpoints and
stepping. The extension's default build task already enables it.

If they are elsewhere, set `emulatorBin` to the path of `copperline`;
`copperline-ctl` is looked up in the same folder. Only if it lives somewhere
else, also set `copperlineAdapter` to its path. These are file paths, without
quotes or command-line arguments embedded in the string. Windows paths can use
forward slashes, for example `C:/Tools/Copperline/copperline.exe`. The separate Copperline VS Code
extension is not required.

## Launch settings

Keep the usual `type: "amiga-assembly"` and select `emulatorType: "copperline"`.
The extension runs `copperline-ctl --dap` and maps the shared launch settings:

| Setting | Copperline behaviour |
| --- | --- |
| `program` | Local Amiga executable to run. |
| `stopOnEntry` | Stop at entry; defaults to true for launch, false for attach. |
| `emulatorBin` | Emulator executable (`copperline` in the adapter's arguments); `copperline-ctl` is found beside it. |
| `emulatorArgs` | Extra emulator flags (`extraArgs` in the adapter's arguments). |
| `copperlineAdapter` | Optional override for the adapter executable; defaults to `copperline-ctl` beside `emulatorBin`, or on PATH. |
| `copperlineOptions` | Copperline-specific launch or attach arguments. |

To choose the Amiga, the simplest is the `machine` setting, the same for all the
emulators: see [Choose the Amiga machine](Amiga-machine). The options of
`copperlineOptions` have priority over it: for example, to use an A1200 with 8 MB
fast RAM, add `"model": "A1200"` and `"fast": "8M"` inside `copperlineOptions`. You can also select a TOML `config`,
a Kickstart `rom`, or use `headless: true` to debug without an emulator window.
`factory: true` ignores Copperline's saved launcher default, making the example
independent of that setting. A `copperline.toml` in the working directory can
still supply machine settings.

Other useful options include `args` for the guest program's arguments,
`entryPoint` for a symbol such as `main`, `symbolFile` for an ELF containing
DWARF, and `sourceMap` for sources built under another directory.
`copperlineOptions.cwd` sets the working directory for both adapter and emulator;
it defaults to the workspace folder. VS Code variables such as
`${workspaceFolder}` work inside the options, too.

See the [Copperline DAP reference](https://github.com/CopperlineHQ/Copperline/blob/main/docs/debugger/dap.md)
for the meaning of these options and the supported debug information formats.
UAE-specific settings such as `remoteProgram`, `serverPort`, `exceptionMask`
and UAE command-line flags do not configure Copperline. Select exception
breakpoints in VS Code's Breakpoints view instead.

## Attach to a running emulator

Start Copperline with a control-info file:

```sh
copperline --factory --run uae/dh0/myprogram --control-gui :0 --control-info copperline-control.json
```

Then use **Amiga-Assembly: Copperline Attach**:

```json
{
    "type": "amiga-assembly",
    "request": "attach",
    "name": "Copperline Attach",
    "emulatorType": "copperline",
    "program": "${workspaceFolder}/uae/dh0/myprogram",
    "stopOnEntry": true,
    "copperlineOptions": {
        "controlInfo": "${workspaceFolder}/copperline-control.json"
    }
}
```

The example explicitly stops at the program's entry point. If `stopOnEntry`
is omitted from an attach configuration, it defaults to false, so the program
continues when it loads. Set it to true when you want an entry stop.

Alternatively, supply `address` and `token` inside `copperlineOptions`.
Disconnecting an attached session leaves the emulator running; stopping a
launched session closes the emulator.

## Debug a floppy

The `floppy` setting is not available with Copperline, whose launch request
needs a program. You can start Copperline with the disk, then attach to it:

```sh
copperline --factory --model A500 --control-gui :0 --control-info copperline-control.json build/disk.adf
```

Use the attach configuration above, without `stopOnEntry`. The emulator does not
wait for the debugger: attach at once, then add an instruction breakpoint at the
address of your program, or pause. `program` is required but not used to find the
code: it is shown disassembled, without its sources. To debug a floppy with its
sources, or from its boot block, use
[WinUAE or FS-UAE](Debugging-emulator#debugging-a-floppy-trackloader).

## Debugger views

Use VS Code's Variables, Watch, Call Stack, Disassembly and memory views.
Copperline provides registers and custom-chip state through its variable
scopes (from Copperline 1.3.0, the program's segments too), and supports
reverse stepping through its adapter.

From extension 1.9.1, the extension's own debugger features work as they do
with FS-UAE and WinUAE (see [Debugger commands](Debugging-emulator#debugger-commands)):

- The **DISASSEMBLED MEMORY** panel shows the instructions from the PC at
  each stop.
- The Debug Console and the Watch view accept the debugger commands `m`
  (memory dump; `m address,size,d` disassembles instead), `M` (set memory),
  `d` (disassemble CPU instructions), `c` (disassemble Copper instructions;
  `c 1` and `c 2` follow the lists COP1LC and COP2LC point to) and `h` (help),
  and the expressions `@(expr[,size])`, `@s(expr[,size])`, `#{symbol}` and
  `${symbol}`. A command in the Watch view is updated at every stop.
- Hovering a label shows the memory there, and a label or an address register
  added to the Watch view expands to a memory dump. The **Display > Memory
  Format: Hover** and **Watch** settings set their size and layout.
- **Amiga Assembly: Disassemble memory** and **Amiga Assembly: Disassemble
  copper memory** open the disassembly in an editor, and **View as Decimal**,
  **View as Hex** and **View as Binary** on a variable change how it is shown,
  in the Watch view too.

The DISASSEMBLED MEMORY panel works with any Copperline release. The other
features need Copperline 1.3.0 or later; with an older release use the
Disassembly view and Copperline's own expressions (`[expr]` memory reads,
`d0.w`). The Debug Console also takes `!method {json}` to send a raw
Copperline control-protocol request, for example
`!capture.screenshot {"path": "/tmp/screen.png"}`. See the
[Copperline DAP reference](https://github.com/CopperlineHQ/Copperline/blob/main/docs/debugger/dap.md#debugger-commands)
for the details.

## Profiling

During a debug session, **Amiga Assembly: Profile a frame** and **Amiga Assembly: Profile several frames...** capture a profile with Copperline, shown by the profile viewer of VS Code. Copperline 1.4.0 or later is recommended: older versions can capture fewer frames than asked. The **Inside the Amiga** view needs the bundled WinUAE or FS-UAE. See the [Profiler](Profiler) page.

## Testing the integration

The normal extension test suite includes the configuration and adapter-selection
tests. To also run the headless launch and attach tests with an installed
Copperline:

```sh
npm run test-compile
COPPERLINE_INTEGRATION=1 npm test
```

In Windows PowerShell, set the environment variable first (it stays set for the
rest of the session):

```powershell
npm run test-compile
$env:COPPERLINE_INTEGRATION = "1"
$env:COPPERLINE_CTL = (Resolve-Path .\resources\examples\vscode-amiga-wks-example\emulator\copperline\copperline-ctl.exe).Path
$env:COPPERLINE_BIN = (Resolve-Path .\resources\examples\vscode-amiga-wks-example\emulator\copperline\copperline.exe).Path
npm test
Remove-Item Env:COPPERLINE_INTEGRATION, Env:COPPERLINE_CTL, Env:COPPERLINE_BIN   # optional cleanup
```

The tests assemble a small program with the extension's bundled vasm, start it
through VS Code, check source breakpoints, stepping, registers, memory,
disassembly and the DISASSEMBLED MEMORY panel's request, then check both attach
methods and disconnect behaviour. Set
`COPPERLINE_CTL`, `COPPERLINE_BIN` or `VASM` to executable paths if needed.
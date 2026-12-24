An option in the extension can retrieve a example workspace from github and prepare it as a bootstrap.

![Downloading an example workspace](images/ExampleWksDownload.gif)

The workspace is [in the repository of the extension](https://github.com/prb28/vscode-amiga-assembly/tree/master/resources/examples/vscode-amiga-wks-example).

## The examples

The program starts with a menu. Choose an example with the keys 1 to 8, or with the mouse and its left button. In an example, the left button or Esc comes back to the menu.

| | Example | Source | What it shows |
|---|---|---|---|
| 1 | Copper | `example_copper.s` | Colors changed at a position of the beam, without any bitplane |
| 2 | Bitplanes | `example_bitplanes.s` | The bits of 3 bitplanes make 8 colors |
| 3 | Sprites | `example_sprites.s` | Two sprites move over a picture that never changes |
| 4 | Blitter | `example_blitter.s` | A ball is erased, then copied, for each picture |
| 5 | Parallel | `example_parallel.s` | The CPU and the blitter share the bus: the colors show the time |
| 6 | Audio | `example_audio.s` | The DMA plays a sound, the CPU only chooses the notes |
| 7 | Complete | `example_demo.s` | All together, with an interrupt |

## See what happens inside

1. Start a debug session with the bundled WinUAE (or FS-UAE), continue after the entry point, and choose an example.
2. Run the command `Amiga Assembly: Profile a frame`.
3. In the profile, choose **Inside the Amiga**. The [Profiler](Profiler#the-inside-the-amiga-view) page explains this view.

The comments at the top of each source file say what to look at.

To start an example directly, without the menu, set `START` to its number in `gencop.s`.

## Start it from a floppy

From extension 1.10.2, the same program can also be started from a disk without AmigaDOS (trackloader). Choose the launch configuration **WinUAE Trackloader Debug** or **FS-UAE Trackloader Debug**: it builds `build/trackloader.adf`, starts the Amiga with this disk and stops at the first instruction of `gencop.s`.

| File | What it does |
|---|---|
| `trackloader/bootblock.s` | Boot block: loads the program from the disk at $40000 and starts it |
| `trackloader/raw.ld` | Linker script: puts the program at the same address in the binary written on the disk |
| `.vscode/tasks.json` | The task `trackloader: create ADF` builds the program twice, for the debugger and for the disk, then the ADF |

See [Debugging a floppy](Debugging-emulator#debugging-a-floppy-trackloader) to do the same with your program, or with a disk without its sources.

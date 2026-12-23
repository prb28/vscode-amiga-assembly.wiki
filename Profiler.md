The profiler captures one or more frames of your program during a debug session. The result has two views:
- **Profiler**: where the time of the frame goes, for each routine and each line.
- **Inside the Amiga**: what the CPU, the blitter, the Copper and the DMA do at the same time, in slow motion.

It is available from version 1.10.0 of the extension.

## Supported emulators

|`emulatorType`|Profiler|Inside the Amiga|
|---|---|---|
|`winuae` (bundled)|Yes|Yes|
|`fs-uae` (bundled)|Yes|Yes, but about 10 % of each line and the last lines of the picture are shown as not recorded|
|`copperline`|Yes, in the profile viewer of VS Code. Version 1.4.0 or later is recommended: older versions can capture fewer frames than asked|No|
|`winuae6` (official WinUAE)|No|No|

On Windows, prefer the bundled WinUAE: its capture is the most complete.

## Profile a program

1. Start your program with a [debug configuration](Debugging-emulator#launch-configurations). It must be started with the debugger: a configuration with `noDebug` cannot be profiled.
2. Continue after the entry point, until the program shows what you want to measure.
3. Run one of these commands (F1), or use its button in the debug toolbar:
   - **Amiga Assembly: Profile a frame** (flame icon): captures one frame;
   - **Amiga Assembly: Profile several frames...** (graph icon): asks for the number of frames, from 1 to 100.

There is no need to pause the program: it is paused during the capture, then it continues. The profile opens in a new tab.

No program to try? The [example workspace](Example-workspace) has one example for each part of the Amiga.

## The Profiler view

![Profiler view](images/profiler.png)

From top to bottom:
- **Frames**: with several frames, click on a picture to choose the frame.
- **Summary**: the most expensive routine and line (click to open the source), the CPU time left, and the use of the bus.
- **Timeline**: the bus, the blits, and the routines called during the frame. Click on it to place the time cursor: the other tabs show the state of the machine at this time.
- **Details**: the tabs below.

The list at the right of the filter changes the unit: microseconds, cycles, rasterlines or % of the frame.

|Tab|Content|
|---|---|
|Profiler|Time of each routine: *Self Time* is its own time, *Total Time* includes the routines it calls|
|Assembly|Cost of each instruction|
|Screen|The picture of the frame|
|Resources|The bitmaps and the sprites found in the frame|
|Blitter|The list of the blits|
|Compare|The differences with an older profile|
|Copper, Custom Registers, Memory|The copper list, the registers and the memory|

### Waiting is not working

The loops that only wait are found automatically, and are shown apart from the work:
- `[Blitter wait]`: the CPU waits for the end of a blit;
- `[Idle]`: the CPU waits for the next frame, an interrupt or an input. This is the time you have left.

### Costs in the source files

The costs of the selected frame are also shown in your source files: at the end of each line, and above each routine. They disappear when you modify a measured file. To remove them, click on the cost above a routine, or run **Amiga Assembly: Clear the profile costs in the source files**.

### Compare two profiles

1. Profile your program, then modify it, build it and profile it again.
2. In the new profile, open the **Compare** tab and click **Compare with an older profile...**.
3. Choose the profile made before your changes.

The tab shows what each routine and each line gained or lost. Capture several frames for both profiles: the comparison uses their average.

The profiles are kept in the `amiga-assembly-profiles` folder of the temporary directory of your system. Copy the folder of a profile elsewhere to keep it.

## The Inside the Amiga view

Open a profile made with the bundled WinUAE or FS-UAE, and click **Inside the Amiga** at the top.

![Inside the Amiga view](images/inside.png)

This view shows one line of the screen. A line has 227 *slots* of about 280 ns, and only one device can use the chip bus in each slot.

- **The picture**: click on it to move the beam. The colored columns on its right show which devices use the bus in each line.
- **The panel on the right**: who has the bus now, what the others do at the same time, and how the bus is shared on this line.
- **The tracks**: one row for each device, and the bus at the bottom. The numbers mark the moments when one device acts on another, for example when the end of a blit lets the CPU go on. They are explained below the tracks.

### Move in the frame

|Action|Control|
|---|---|
|Run in slow motion|**Play**, with the speed `slow`, `normal` or `fast`|
|Previous or next slot|◀ ▶, or the left and right arrow keys|
|Previous or next line|**▲ Line** **▼ Line**, or the up and down arrow keys|
|Go to an event|**Interrupt**, **Copper wake-up**, **Blit start**, **Blit end**, **Color by the CPU**|
|Next use of the bus by a device|Click on the name of its track|

The arrow keys work after a click in the view.

### See the memory

Below the tracks, three sections follow the beam:
- **The bitplanes in memory**: the word under the beam, the bits that make the number of the color, and the blit or the routine that wrote this pixel. **Go to this moment** shows when it was written.
- **The sprites in memory**: the data of the sprites.
- **The blit in memory**: the sources and the destination of the blit, which fill while it works.

With a double buffer, the picture is prepared one frame ahead. Profile several frames to find what wrote a pixel.

## Troubleshooting

|Problem|Solution|
|---|---|
|The commands are not available|Start a debug session first|
|*The official WinUAE has no profiler*|Use `winuae`, `fs-uae` or `copperline` as `emulatorType`|
|*A session with 'debugServer' cannot be profiled*|Remove `debugServer` from the launch configuration|
|*The emulator did not count the cycles of the CPU*|The [machine](Amiga-machine) has a 68040 or 68060: choose a 68030 or older CPU to profile|
|**Inside the Amiga** is not shown|The profile was made with Copperline: use the bundled WinUAE or FS-UAE|
|With FS-UAE, some lines have no cost|FS-UAE does not give the position of all the instructions: their time is counted in the routine, not in its lines. Use WinUAE if you can|

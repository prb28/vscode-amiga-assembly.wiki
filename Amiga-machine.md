The Amiga your program runs on is chosen once, in `launch.json`, with the same setting for all the emulators: the bundled WinUAE and FS-UAE, [WinUAE 6.1](Debugging-emulator) and [Copperline](Copperline). No emulator option to learn.

It is available from version 1.10.0 of the extension.

## Choose it in the view

Run the command **Amiga Assembly: Configure the Amiga machine** (F1).

![Amiga machine](images/machine.png)

1. **Computer**: click the Amiga you want. Its standard configuration is shown below the pictures.
2. **Expansions**: check what was added to it, as on a real Amiga: an accelerator card (another CPU), a floating point unit (FPU), fast RAM, the trapdoor slow RAM of the Amiga 500, the ECS chipset of the later Amiga 500, an NTSC display. Leave them unchecked for the standard computer.
3. **System ROM (Kickstart)**: unchecked, the emulator starts with a free replacement, AROS, enough for most programs that use the hardware. Check it and click **Browse...** to use your own Kickstart ROM: they are under copyright, you need your own copy. The view says which Kickstart the computer was sold with.
4. **Build**: assemble for the CPU of this Amiga. The vasm options of `tasks.json` become `-m68020`, `-m68882`... and the assembler then refuses the instructions this CPU does not have. Unchecked, the view warns you when your build is for a more recent CPU than the one of the Amiga: the program could crash.

The **Your Amiga** panel sums up the machine, and lists the launch configurations of `launch.json`: check the ones that must use it, the others keep their machine. You can so have one configuration for an Amiga 500 and another one for an Amiga 1200. Click **Save** to write it, then press F5 to start your program. **Standard** removes the expansions, **Open launch.json** shows the result.

If the project has no `launch.json` yet, **Save** creates one, with a launch configuration for the program built by `tasks.json`. If `launch.json` or `tasks.json` has a syntax error, the view gives its line and changes nothing.

## The `machine` setting

The view writes the property `machine` in the `amiga-assembly` launch configurations you checked. You can also write it by hand:

```json
"machine": {
    "model": "A1200",
    "fastRam": "4M"
}
```

Only the model is needed: the other properties change its standard configuration, as an expansion would.

|Model|Standard configuration|Sold with|
|-----|----------------------|---------|
|`A500` (default)|68000, original chipset (OCS), 512 KB of chip RAM, 512 KB of slow RAM|Kickstart 1.3|
|`A500+`|68000, enhanced chipset (ECS), 1 MB of chip RAM|Kickstart 2.04|
|`A600`|68000, ECS, 1 MB of chip RAM|Kickstart 2.05|
|`A1200`|68EC020, AGA chipset, 2 MB of chip RAM|Kickstart 3.0 / 3.1|
|`A3000`|68030 and 68882 FPU, ECS, 1 MB of chip RAM, 1 MB of fast RAM|Kickstart 2.04|
|`A4000`|68040, AGA, 2 MB of chip RAM, 4 MB of fast RAM|Kickstart 3.0 / 3.1|
|`CD32`|68EC020, AGA, 2 MB of chip RAM|Kickstart 3.1 and the CD32 extended ROM|

|Name|Description|
|----|-----------|
|cpu|`68000`, `68010`, `68020`, `68030`, `68040` or `68060`: an accelerator card. Not older than the CPU of the model. A 68020 is a 68EC020 (24-bit addresses), except in the A3000 and A4000.|
|fpu|`true`: a 68882 with a 68020 or 68030, the FPU of a 68040 or 68060. `false` with a 68040 or 68060: a 68LC040 or 68LC060. A 68000 or 68010 cannot have one.|
|chipset|`OCS`, `ECS` or `AGA`. Only the Amiga 500 can change it (`ECS`, needed for 1 MB of chip RAM).|
|chipRam|`512K`, `1M` or `2M`, as the chipset allows (512 KB at most with OCS).|
|slowRam|`512K` or `0`: the trapdoor expansion at `$C00000` of the Amiga 500 and 500+.|
|fastRam|`0`, `1M`, `2M`, `4M` or `8M`: Zorro II fast RAM.|
|video|`PAL` (Europe, 50 frames per second, 312 lines) or `NTSC` (America and Japan, 60 frames per second, 262 lines).|
|kickstart|Optional, path of a Kickstart ROM. Without it, the emulators use the free AROS ROM (WinUAE 6.1 can use a Kickstart it already knows).|

A machine that cannot exist (an FPU on a 68000, AGA on an Amiga 500...) is refused when the debug session starts, with a message that says what to change.

## Good to know

- The options in `emulatorArgs` and `copperlineOptions` have priority over `machine`, so the existing configurations keep working: `quickstart=...` or `chipset=...` for WinUAE, `--amiga_model=...` or `--chip_memory=...` for FS-UAE, `model` or `chip` for Copperline. When they choose a model or a configuration file (`quickstart=...`, `-f my.uae`, `--amiga_model=...`, `my.fs-uae`, `model` or `config`), `machine` is not used at all, not even its `kickstart`. The view shows the launch configurations that use them: remove these options to use the machine of the view.
- The [profiler](Profiler) of the bundled emulators works with a 68030 or older CPU: they do not count the cycles of a 68040 or 68060. To profile on an Amiga 4000, choose a 68030.
- The bundled WinUAE cannot start a CD32 with AROS: choose a Kickstart 3.1 ROM, or use another emulator.
- With a more recent CPU and very little memory (an Amiga 500 without slow RAM, an Amiga 600 with FS-UAE), AROS does not start in the bundled emulators: add fast RAM, or choose a Kickstart ROM. The view warns you.
- Without a Kickstart, WinUAE 6.1 takes a ROM it already knows, which can be older than the one of the model (Kickstart 1.3 for an Amiga 600, for example).
- With AROS, FS-UAE emulates the A1200 and the CD32 with a 68020 instead of a 68EC020: AROS does not start on its 68EC020. The programs run the same.
- The Amiga 1000 is not available: some emulators need its boot ROM and a Kickstart disk. An Amiga 500 without slow RAM runs the same programs. The Amiga 2000 is an Amiga 500 for a program.
- A program that uses the AGA registers does not run on an Amiga 500, 500+, 600 or 3000.

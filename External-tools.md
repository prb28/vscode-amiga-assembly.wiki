The extension can be used without external binaries. But some features are only supported if there are the associated binary files.

In the background the [prebuilt binaries](Prebuilt-binaries) are downloaded

But to have the latest one you can build it yourself.
## Building
- [VASM](http://sun.hasenbraten.de/vasm/index.php?view=main): m68k compiler
- [VLINK](http://sun.hasenbraten.de/vlink/index.php?view=main): m68k linker

## Running / Debugging
- [FS-UAE](https://fs-uae.net/): the Amiga emulator multi-platform 
- [WinUAE](https://www.winuae.net/): the Amiga emulator for Windows only

The remote debugging option is not merged in the current release of FS-UAE, you must use the emulators bundled with [UAE-DAP project](https://github.com/grahambates/uae-dap)

## Disassembler
- [Capstone](http://www.capstone-engine.org/): the cstool binary is called to disassemble, it must be a version with m68k support.

## ADFTools
- [ADFTools](https://github.com/bos4711/adftools): tools to create and modify the ADF disk files from Rikard Bosnjakovic. For amiga assemble build use my [forked repository](https://github.com/prb28/adftools).

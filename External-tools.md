The extension can be used without external binaries. But some features are only supported if there are the asociated binary files.

## Busy man solution
There are some binaries that I've built for test: [binaries](Prebuilt-binaries).

## Building
- [VASM](http://sun.hasenbraten.de/vasm/index.php?view=main): m68k compiler
- [VLINK](http://sun.hasenbraten.de/vlink/index.php?view=main): m68k linker

## Running
- [FS-UAE](https://fs-uae.net/): the Amiga emulator

## Debugging
The remote debugging option is not merged in the current release of FS-UAE, you must compile the fork from one of these locations:
- [Daniel Collin version](https://github.com/emoon/fs-uae) with gdb remote protocol
- [My work in progress version](https://github.com/prb28/fs-uae) with the latests modifications, may need to have the latest devlopment plugin installed

## Disassembler
- [Capstone](http://www.capstone-engine.org/): the cstool binary is called to disassemble, it must be a version with m68k support.

## ADFTools
- [ADFTools](https://github.com/bos4711/adftools): tools to create and modify the ADF disk files from Rikard Bosnjakovic.
- [ADFLib](https://github.com/lclevy/ADFlib): Library from Laurent Clévy used by the ADFTools.

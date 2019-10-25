_new in version 0.7.0_
## Prerequisites
The [Capstone](https://github.com/aquynh/capstone) **cstool** executable must have been compiled to your os with the m68k enabled.

## Configure capstone path

![Configure capstone](images/configureCapstone.gif)

## Disassemble an Amiga binary file

![Disassemble a file](images/disassembler.gif)

## Disassemble memory during debugging

During the debugging it is possible de disassemble a memory block see the [debugging](Debugging-emulator) page.

## Disassemble the copper list during debugging
_new in version 0.10.0_

![Disassemble a copper list](images/copperdisassembly.gif)

Options:
- 1: The first current copper list address **COP1LC**
- 2: The second current copper list address **COP2LC**
- $hexaddress: Disassemble a memory location
- ${mycoppermemory}: Disassemble a memory location designed in a symbol
- #{mycoppermemory}: Disassemble a memory location pointed by the contents of a symbol

_new in version 0.7.0_
## Prerequisites
Install FS-UAE or WinUAE or get the [binary files](External-tools).
Same process can be applied with WinUAE.

## Prepare the workspace
### Create a fs-uae _virtual disk drive_.
This is only a directory that will host your program file and the startup script for the Amiga.

Create directories:
- uae
- uae/dh0
- uae/dh0/s

### Create a startup script
Create the file _uae/dh0/s/Startup-Sequence_ and type :
```
myprogram
```

### Configure vlink linker to output the program in the destination directory
Edit the vlink setting:
```json
"amiga-assembly.vlink": {
    "enabled": true,
    "file": "my/path/to/vlink",
    "includes": "**/*.{s,S,asm,ASM}",
    "excludes": "",
    "exefilename": "../uae/dh0/myprogram",
    "options": [
        "-bamigahunk",
        "-Bstatic"
    ]
}
```
**Attention, the directory is relative to the build dir**

## Build and verify
Now if you [build](Building) your program, you will get your binary in _uae/dh0/myprogram_.

![Prepare Run](images/prepareRun.gif)



_new in version 0.7.0_
## Prerequisites
Install FS-UAE or at least get the [binary file](External-tools).

## Prepare the workspace
### Create a fs-uae _virtual disk drive_.
This is only a directory that will host your program file and the startup script for the Amiga.

Create directories:
- fs-uae
- fs-uae/hd0
- fs-uae/hd0/s

### Create a startup script
Create the file _fs-uae/hd0/s/Startup-Sequence_ and type :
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
    "exefilename": "../fs-uae/hd0/myprogram",
    "options": [
        "-bamigahunk",
        "-Bstatic"
    ]
}
```
**Attention, the directory is relative to the build dir**

## Build and verify
Now if you [build](Building) your program, you will get your binary in _fs-uae/hd0/myprogram_.

![Prepare Run](images/prepareRun.gif)



_new in version 0.6.0_
## VASM and VLINK integration
You can compile your program with [VASM](http://sun.hasenbraten.de/vasm/) and [VLINK](http://sun.hasenbraten.de/vlink/).

Setup:
- Download sources and compile VASM : http://sun.hasenbraten.de/vasm/index.php?view=compile
- Download sources and compile VLINK : http://sun.hasenbraten.de/vlink/index.php?view=compile
- Configure Amiga Assembly (**don't forget to enable VASM and VLINK**):
```json
{
    "amiga-assembly.vasm": {
        "enabled": true,
        "file": "my/path/to/vasmm68k_mot",
        "options": [
            "-m68000",
            "-Fhunk",
            "-linedebug"
        ]
    },
    "amiga-assembly.vlink": {
        "enabled": true,
        "file": "my/path/to/vlink",
        "includes": "**/*.{s,S,asm,ASM}",
        "excludes": "",
        "exefilename": "a.out",
        "options": [
            "-bamigahunk",
            "-Bstatic"
        ]
    }
}
```
- Relaunch Visual Studio Code

Now you can launch the build :
- Saving a file will produce a file in the build directory : 'build/myfile.o'.
- or Ctrl + Shift + P (or Command + Shift + P on Mac), and then search for Build Workspace: all the files will be built and the executable will be created.
- or click on the "Build" button on the status bar to build the workspace.

![Output window screenshot](images/buildworkspace.gif)

## Compilation diagnostics
VASM will produce errors in the editor.
There is a output window to see the raw output from the compiler and linker.

![Diagnostics screenshot](images/diagnostics.gif)

## Settings
### Global

|option|description|
| ---|--- |
|buildDir| (_new in version 0.19.0_) Specifies the path to the build directory|
|tmpDir| (_new in version 0.19.0_) Specifies the path to the temporary build directory|

### VASM

|option|description|
| ---|--- |
|enabled| Enables the build with VASM|
|file| VASM executable file with path|
|options| build options sent to VASM, see the [documentation](http://www.ibaug.de/vasm/doc/vasm.pdf) or [this](http://sun.hasenbraten.de/vasm/index.php?view=main) for more information|

### VLINK
|option|description|
| ---|--- |
|enabled| Enables the link with VLINK|
|file| VLINK executable file with path|
|includes| files to include in the link|
|excludes| files to exclude from the link|
|entrypoint| (_new in version 0.17.0_) first '.o' file to send to the liker: entry point of the program. The filename is searched in the vlink path and compared without extension: you may type "mysource.s" or "mysource.o"|
|exefilename| Output executable file linked relative to the build dir|
|options| build options sent to VLINK, see the [vlink site](http://sun.hasenbraten.de/vlink/index.php?view=main) for more information|

## Configure the build dir and temporary build dir
```json
{
    "amiga-assembly.buildDir": "build",
    "amiga-assembly.tmpDir": "/tmp",
}
```

If it is a relative path it will be considered from the first folder in workspace.

## Create a default Build task

### For version 0.22 and upper

Create a custom task un vscode (or a .vscode/tasks.json) and add:
```json
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "amigaassembly",
			"problemMatcher": [],
			"label": "amigaassembly: build",
			"group": {
				"kind": "build",
				"isDefault": true
			}
		}
	]
}
```

### Before version 0.21

Create a custom task un vscode (or a .vscode/tasks.json) and add:
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Amiga Build",
            "type": "process",
            "command": "${command:amiga-assembly.build-vasm-workspace}",
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```

## Adding pre and post build tasks
This can be done with vscode tasks, create a .vscode/tasks.json with:
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "PreBuildTask",
            "command": "echo",
            "args": [
                "start"
            ]
        },
        {
            "label": "Amiga Build",
            "type": "process",
            "command": "${command:amiga-assembly.build-vasm-workspace}",
            "dependsOn": [
                "PreBuildTask"
            ]
        },
        {
            "label": "Complete Build (with postbuild)",
            "command": "echo",
            "args": [
                "end"
            ],
            "dependsOn": [
                "Amiga Build"
            ]
        }
    ]
}
```
For further documentation: [vscode tasks](https://code.visualstudio.com/Docs/editor/tasks).
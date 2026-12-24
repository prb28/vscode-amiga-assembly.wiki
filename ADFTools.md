## Create an ADF disk file 
The task **amigaassembly: create ADF** is used to create a bootable ADF file from a directory where your produced binaries are stored.
To learn more on tasks in Visual Studio Code please read the documentation https://code.visualstudio.com/Docs/editor/tasks.

![Create ADF file task](images/ADFTask.gif)

## Task definitions

File : .vscode/tasks.json

```json
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "amigaassembly",
			"adfgenerator": {
				"ADFToolsParentDir": "${config:amiga-assembly.binDir}",
				"sourceRootDir": "uae/dh0",
				"outputADFFile": "./build/disk.adf",
				"includes": "**/*",
				"excludes": "**/.*",
				"adfCreateOptions": [
					"--label=MYDISK"
				]
			},
			"problemMatcher": [],
			"label": "amigaassembly: create ADF"
		}
	]
}
```

|option|description|
| ---|--- |
|ADFToolsParentDir| Parent dir of the ADFTools binaries (adfcreate, adfinst, adfcopy, etc.)|
|sourceRootDir| Root dir of the files and directories to copy on the ADF disk image. If it is set to "", no files will be added|
|outputADFFile| Name and path to the output ADF file|
|includes| Filter for the filenames to include in the copy|
|excludes| Filter for the filenames to exclude from the copy|
|adfCreateOptions| <br>Options for the adf creation<br><p>-f, --file-system=INT file-system for the disk<br>0 - OFS (default)<br>1 - FFS<br>2 - I-OFS<br>3 - I-FFS<br>4 - DC-OFS<br>5 - DC-FFS</p><br>-H  --hd format with high density<br>-l, --label=NAME use NAME as disk label |
|bootBlockSourceFile|  Will build this assembly source file and add it as a boot block|
|rawFiles| Files written on the sectors of the disk, without file system: a list of `{ "file": "build/game.bin", "offset": 1024 }`. `offset` is the position on the disk in bytes, from 1024 (after the boot block). They replace what is at this position, and AmigaDOS does not see them. `sourceRootDir` is not needed with them. See [below](#task-definition-of-a-program-loaded-by-its-boot-block)|

## Task definition to create an empty ADF file with a boot block
```json
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "amigaassembly",
			"adfgenerator": {
				"ADFToolsParentDir": "${config:amiga-assembly.binDir}",
				"sourceRootDir": "uae/dh0",
				"outputADFFile": "./build/disk.adf",
				"includes": "**/*",
				"excludes": "**/.*",
				"adfCreateOptions": [
					"--label=MYDISK"
				],
				"bootBlockSourceFile": "bblock.s"
			},
			"problemMatcher": [],
			"label": "bootable ADF"
		}
	]
}
```

### Example of boot code

```assembly
; Boot definition
boot:
;OxOO
  dc.l      "DOS"<<8         ; DiskType
;OxO4
  dc.l      0                ; Checksum will be added by the build 
;OxO8
  dc.l      880              ; Rootblock

;OxOc
  lea       dos(pc),a1       ;name
  jsr       -96(a6)          ;FindResident()
  tst.l     d0
  beq.b     error2           ;not found
  move.l    d0,a0
  move.l    22(a0),a0        ;DosInit sub
  moveq     #0,d0
  rts
error2:
  moveq     #-1,d0
  rts

dos:  
  dc.b      "dos.library"
```

### Generated files
You will find in the `build` dir :
- **bblock.o**: the bootblock code binary file
- **bblock.bb**: the bootblock complete 1kb binary file
- **disk.adf**: the generated adf file

The bootblock is built with the vasm options :
- "-m68000"
- "-Fbin"

### Boot block structure

From http://lclevy.free.fr/adflib/adf_info.html

|offset|size|number|name|meaning|
| --- | --- | --- | --- | --- |
|0/0x00|char|4|DiskType|'D''O''S' + flags|
|4/0x04|ulong|1|Chksum|special block checksum|
|8/0x08|ulong|1|Rootblock|Value is 880 for BB and HD <br>(yes, the 880 value is strange for HD)|
|12/0x0c|char|*|Bootblock code|The size for a floppy disk is 1012,<br>for a harddisk it is<br>(DosEnvVec->Bootblocks * BSIZE) - 12|

Disk type flag values (3 least significant bits) :

||set|clr|
| --- | --- | --- |
|0|FFS|OFS|
|1|INTL ONLY|NO_INTL ONLY|
|2|DIRC & INTL|NO_DIRC & INTL|

The DiskType flag informs of the disk format :
- OFS = Old/Original File System, the first one. (AmigaDOS 1.2)
- FFS = Fast File System (AmigaDOS 2.04)
- INTL = International characters Mode (see section 5.4).
- DIRC = stands for Directory Cache Mode. This mode speeds up directory listing, but uses more disk space (see section 4.7). 

## Task definition of a program loaded by its boot block

A trackloader reads the sectors of the disk itself, without AmigaDOS: the program is written just after the boot block with `rawFiles` (from extension 1.10.2).

```json
{
	"type": "amigaassembly",
	"adfgenerator": {
		"outputADFFile": "build/trackloader.adf",
		"adfCreateOptions": [
			"--label=TRACKLOADER"
		],
		"bootBlockSourceFile": "trackloader/bootblock.s",
		"rawFiles": [
			{
				"file": "build/gencop.bin",
				"offset": 1024
			}
		]
	},
	"problemMatcher": [],
	"label": "trackloader: create ADF"
}
```

The file must be a raw binary, linked for the address where the boot block loads it (vlink `-brawbin1`). The [example workspace](Example-workspace#start-it-from-a-floppy) has the boot block, the linker script and the tasks that build it. To debug this disk, see [Debugging a floppy](Debugging-emulator#debugging-a-floppy-trackloader).

## Chaining the build

You can chain the run < ADF creation < build process. 

In the .vscode/launch.json configuration add :
```json
	{
		"type": "winuae",
		...
		"preLaunchTask": "amigaassembly: create ADF"
	}
```

In .vscode/tasks.json :
```json
	{
		"type": "amigaassembly",
		...
		"label": "amigaassembly: create ADF",
		"dependsOn": [
			"amigaassembly: build"
		]
	}
```
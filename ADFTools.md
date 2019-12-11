_new in version 0.11.0_
## Create an ADF disk file 
This option will create and bootable ADF file from a directory where your produced binaries are stored.

![Create ADF file command](images/ADFDisk.gif)

## Settings

```json
{
	"settings": {
		"amiga-assembly.adfgenerator": {
			"ADFToolsParentDir": "bin",
			"sourceRootDir": "fs-uae/hd0",
			"outputADFFile": "./build/disk.adf",
			"includes": "**/*",
			"excludes": "**/.*",
			"adfCreateOptions": [
				"--label=MYDISK"
			],
			"bootBlockSourceFile": "bblock.s"
		}
	}
}
```

|option|description|
| ---|--- |
|ADFToolsParentDir| Parent dir of the ADFTools binaries (adfcreate, adfinst, adfcopy, etc.)|
|sourceRootDir| Root dir of the files and directories to copy on the ADF disk image. If it is set to "", no files will be added|
|outputADFFile| Name and path to the output ADF file|
|includes| Filter for the filenames to include in the copy|
|excludes| Filter for the filenames to exclude from the copy|
|adfCreateOptions| _new in version 0.15.0_<br>Options for the adf creation<br><p>-f, --file-system=INT file-system for the disk<br>0 - OFS (default)<br>1 - FFS<br>2 - I-OFS<br>3 - I-FFS<br>4 - DC-OFS<br>5 - DC-FFS</p><br>-H  --hd format with high density<br>-l, --label=NAME use NAME as disk label |
|bootBlockSourceFile| _new in version 0.19.0_ Will build this assembly source file and add it as a boot block|

## Setting to create an empty ADF file with a boot block

_new in version 0.19.0_

```json
{
	"settings": {
		"amiga-assembly.adfgenerator": {
			"ADFToolsParentDir": "bin",
			"outputADFFile": "./build/disk.adf",
			"adfCreateOptions": [
				"--label=MYDISK"
			],
			"bootBlockSourceFile": "bblock.s"
		}
	}
}
```

Example of boot code :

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

### To generate the ADF file with the boot block
- Type *F1* key
- Select 'Amiga Assembly: Create ADF file'

You will find in the `build` dir :
- **bblock.o**: the bootblock code binary file
- **bblock.dd**: the bootblock complete 1kb binary file
- **disk.adf**: the generated adf file


### Boot block structure

From http://lclevy.free.fr/adflib/adf_info.html

|offset|size|number|name|meaning|
| --- | --- | --- | --- | --- |
|0/0x00|char|4|DiskType|'D''O''S' + flags|
|4/0x04|ulong|1|Chksum|special block checksum|
|8/0x08|ulong|1|Rootblock|Value is 880 for DD and HD <br>(yes, the 880 value is strange for HD)|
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

_new in version 0.11.0_
## Create an ADF disk file 
This option will create and bootable ADF file from a directory where your produced binaries are stored.

![Create ADF file command](images/ADFDisk.gif)

## Settings

```json
{
	"settings": {
		"amiga-assembly.adfgenerator": {
			"ADFToolsParentDir": "bin/osx",
			"sourceRootDir": "fs-uae/hd0",
			"outputADFFile": "./build/disk.adf",
			"includes": "**/*",
			"excludes": "**/.*",
			"adfCreateOptions": [
				"--label=MYDISK"
			]
		}
	}
}
```

|option|description|
| ---|--- |
|ADFToolsParentDir| Parent dir of the ADFTools binaries (adfcreate, adfinst, adfcopy, etc.)|
|sourceRootDir| Root dir of the files and directories to copy on the ADF disk image|
|outputADFFile| Name and path to the output ADF file|
|includes| Filter for the filenames to include in the copy|
|excludes| Filter for the filenames to exclude from the copy|
|adfCreateOptions| _new in version 0.15.0_<br>Options for the adf creation<br><p>-f, --file-system=INT file-system for the disk<br>0 - OFS (default)<br>1 - FFS<br>2 - I-OFS<br>3 - I-FFS<br>4 - DC-OFS<br>5 - DC-FFS</p><br>-H  --hd format with high density<br>-l, --label=NAME use NAME as disk label |
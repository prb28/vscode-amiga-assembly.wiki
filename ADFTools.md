_new in version 0.11.0_
## Create an ADF disk file 
This option will create and bootable ADF file from a directory where your produced binaries are stored.

![Create ADF file command](images/ADFDisk.gif)

## Settings

```
{
	"settings": {
		"amiga-assembly.adfgenerator": {
			"ADFToolsParentDir": "bin/osx",
			"sourceRootDir": "fs-uae/hd0",
			"outputADFFile": "./build/disk.adf",
			"includes": "**/*",
			"excludes": "**/.*"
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
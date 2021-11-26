
## 1.0

The build system has been reviewed :
- 3 commands have been replaced by tasks:
    - `amigaassembly: build`: to build the workspace
    - `amigaassembly: build current file`: to build the current file as an executable
    - `amigaassembly: compile current file`: to compile the current file (creates a .o file)
    - `amigaassembly: create ADF`: to create an ADF file
- Builds are triggered in a terminal to show the output
- There is no more the "Build" button in the bottom of the window
- The *launch.json* parameter `"buildWorkspace": true,` is replaced by `"preLaunchTask": "amigaassembly: build"`

### How to migrate your workspace to version 1.0

#### Configure the build

Steps to migrate your workspace:
- Open your folder as a Folder and not a workspace.
- Store your parameters contained in the file **.code-workspace** (vscode-amiga-wks-example.code-workspace), you will not need this file after.
- Remove the workspace file or rename it (vscode-amiga-wks-example.code-workspace -> vscode-amiga-wks-example.json)

Example of contents :

```json
		"amiga-assembly.cstool": "bin/cstool",
		"amiga-assembly.vasm": {
			"enabled": true,
			"file": "bin/vasmm68k_mot",
			"options": [
				"-m68000",
				"-Fhunk",
				"-linedebug"
			]
		},
		"amiga-assembly.vlink": {
			"enabled": true,
			"file": "bin/vlink",
			"includes": "*.s",
			"excludes": "",
			"exefilename": "../uae/dh0/gencop",
			"options": [
				"-bamigahunk",
				"-Bstatic"
			]
		},
		"amiga-assembly.adfgenerator": {
			"ADFToolsParentDir": "bin",
			"sourceRootDir": "uae/dh0",
			"outputADFFile": "./build/disk.adf",
			"includes": "**/*",
			"excludes": "**/.*"
		},
```

- Create a build task

![create build task](images/migrate1_createbuild.gif)

- Update this task according to your saved configuration
#### Configure the launch settings

Steps to configure the launch settings:
- rename the *.vscode/launch.json* file as *.vscode/oldlaunch.json*
- create a new launch configuration

![Create launch](images/migrate1_createlaunch.gif)

- Change the configuration according to the saved *.vscode/oldlaunch.json* file.


# If you do not want to upgrade you can select an old version of the extension in VSCode.

![Install other version](images/installotherversion.png)

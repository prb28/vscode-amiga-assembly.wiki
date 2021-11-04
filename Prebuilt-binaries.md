These binaries are used for some [features](External-tools).

The binaries are provided with the [release assets](https://github.com/prb28/vscode-amiga-assembly/releases) for :
- Windows 10 64b
- Linux debian 9 64b
- Osx 10.11 (El Capitan) 64b

#### Before version 0.21

You can [download](https://github.com/prb28/vscode-amiga-assembly/releases) them and use them with the extension. Take care to get the corresponding version to your extension.

# The binaries are automatically downloaded and updated.
_new in version 0.22.0_

The binaries are automatically downloaded from the project [vscode-amiga-assembly-binaries](https://github.com/prb28/vscode-amiga-assembly-binaries) during the extension activation.

They can be downloaded with the command:
- Type (⇧⌘B) or enter the Command Palette (⇧⌘P or F1) and select `Amiga Assembly: Download binaries`)

Tey can be cleaned with the command:
- Type (⇧⌘B) or enter the Command Palette (⇧⌘P or F1) and select `Amiga Assembly: Clean download binaries`)

## Select a local directory as the binaries directory
Set the value of the setting __amiga-assembly.binDir__ in the workspace (_.vscode/settings.json_).
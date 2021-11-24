These binaries are used for some [features](External-tools).
# The binaries are automatically downloaded and updated.

The binaries are automatically downloaded from the project [vscode-amiga-assembly-binaries](https://github.com/prb28/vscode-amiga-assembly-binaries) during the extension activation.

They can be downloaded with the command:
- Type (⇧⌘B) or enter the Command Palette (⇧⌘P or F1) and select `Amiga Assembly: Download binaries`)

Tey can be cleaned with the command:
- Type (⇧⌘B) or enter the Command Palette (⇧⌘P or F1) and select `Amiga Assembly: Clean download binaries`)

## Select a local directory as the binaries directory
Set the value of the setting __amiga-assembly.binDir__ in the workspace (_.vscode/settings.json_).

```json
{
    "amiga-assembly.binDir": "my/path/to/binaries/directory"
}
```

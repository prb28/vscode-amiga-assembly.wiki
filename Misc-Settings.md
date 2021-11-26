## Change the numerical popup content

When the mouse is over a number or a variable a numerical value popup appears.

![Numerical popup](images/numpopup.gif)

It can be modified in the settings.

- The format setting
```json
{
    ...
    "amiga-assembly.hover.numberDisplayFormat": "#`@dec@` - $`@hex@` - %`@bin@` @ascii@"
    ...
}
```

|Replacement|Description|
| ---|--- |
|@dec@| decimal|
|@oct@| octal|
|@hex@| hexadecimal|
|@bin@| binary|
|@ascii@| text|

Examples for value *$1ff00*:
- default: "#\`@dec@\` - $\`@hex@\` - %\`@bin@\` @ascii@" -> `#130816 - $1.ff00 - %1.11111111.00000000 ..ÿ.`
- Only text: "@ascii@" -> `..ÿ.`
- hex and ascii : "@hex@ __ @ascii@" -> `$1.ff00 __ ..ÿ.`


## URL for the external projects

You can fork these projects to create your references.

|Setting|Description|
| ---|--- |
|amiga-assembly.binariesBranchURL | URL to retrieve the binaries branches: https://github.com/prb28/vscode-amiga-assembly-binaries/archive/refs/heads|
|amiga-assembly.binariesBranchURL | URL to retrieve the binaries tags: https://api.github.com/repos/prb28/vscode-amiga-assembly-binaries/tags|
|amiga-assembly.exampleProjectBranchesURL | URL to retrieve the example project branches: https://github.com/prb28/vscode-amiga-wks-example/archive/refs/heads|
|amiga-assembly.exampleProjectTagsURL | URL to retrieve the example project tags: https://api.github.com/repos/prb28/vscode-amiga-wks-example/tags|

## The binaries directory

|Setting|Description|
| ---|--- |
|amiga-assembly.binDir |Directory containing the binaries|

## Changing the logs

|Setting|Description|
| ---|--- |
|amiga-assembly.logLevel|Specifies the level of the logs|

# Build misc settings

|Setting|Description|
| ---|--- |
|amiga-assembly.ASMOneCompatibilityEnabled |Enables the ASMOne source compatibility commands|
|amiga-assembly.checkErrorOnSave | Compiles the current assembler file on save to show errors. If you want to use the formatter without the control of vasm as syntax checker set it to *false*|

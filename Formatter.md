_new in version 0.4.0_
## Format a document
The assembly language will be formatted with the standard shortcuts :
- On Windows Shift + Alt + F
- On Mac Shift + Option + F
- On Ubuntu Ctrl + Shift + I
- or Ctrl + Shift + P (or Command + Shift + P on Mac), and then search for "Format Document".

![Formatting screenshot](images/formatting.gif)

## Format a selection
- The format sizes are calculated only for the selection 

![Formatting screenshot](images/formattingrange.gif)

## Format on typing
- Activate option formatOnType in the settings
```json
{
    ...
    "editor.formatOnType": true,
    ...
}
```

![Formatting screenshot](images/formattingontype.gif)

## Configure spacing between elements

|label|spacing|instruction|spacing|data|spacing|comment|
|-----|-----|-----|-----|-----|-----|-----|
|`mylabel`|**amiga-assembly.format.labelToInstructionDistance**|`move.l`|**amiga-assembly.format.instructionToDataDistance**|`d0,a0`|**amiga-assembly.format.dataToCommentsDistance**|`; mycomment`|

## Set a preferred comment and/or instruction position while formatting a source
_new in version 0.12.0_
- In the workspace or folder settings

```json
{
    ...
    "amiga-assembly.format.preferredCommentPosition": 80,
    "amiga-assembly.format.preferredInstructionPosition": 10
    ...
}
```

|option|description|
| ---|--- |
|preferredCommentPosition| Column of the comments, if not possible it will be placed according to the value of dataToCommentsDistance|
|preferredInstructionPosition| Column of the instructions, if not possible it will be placed according to the value of labelToInstructionDistance|

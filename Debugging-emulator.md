_new in version 0.7.0_
## Prerequisits
Build FS-UAE **version with remote debug** or at least get the [binary file](External-tools).

## Prepare the workspace
Follow [this wiki page](Prepare-emulator)

## Create a debug configuration and debug !
![Launch Debug](images/debug.gif)

## Debugger commands
- '$' is used for the addresse of a symbol
- '#' is used for the addresse pointed by a symbol

### Memory dump
- **m** _address_, _size_[, _wordSizeInBytes_, _rowSizeInWords_, _ab_] with  _a_: show ascii output, _b_: show bytes output

    example: `m 5c50,10,2,4`

- **m** $|#{_register_|_symbol_}, _size_[, _wordSizeInBytes_, _rowSizeInWords_]

    example: `m ${mycopperlabel},10,2,4`

### Disassembled Memory

- **m** _address_|$|#{_register_|_symbol_},_size_,**d**

    example: `m ${pc},10,d`

### Set Memory

- **M** _address_=_bytes_
    example: `M 5c50=0ff534`

- **M** ${_register_|_symbol_}=_bytes_
    example: `M ${mycopperlabel}=0ff534`

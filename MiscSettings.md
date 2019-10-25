## Change the numerical popup content
_new in version 0.18.0_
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


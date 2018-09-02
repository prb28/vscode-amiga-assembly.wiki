## Disable FS-UAE mouse capture
To disable de mouse capture by FS-UAE add the launch option (_.vscode/launch.json_):
```
{
    "configurations": [
        {
            "type": "fs-uae",
            ...
            "options": [
                ...
                "--automatic_input_grab=0"
            ],
            ...
        }
    }
}
```




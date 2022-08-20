# Debug the extension with UAE-DAP project sources
- clone [uae-dap project](https://github.com/grahambates/uae-dap)
```shell
git clone https://github.com/grahambates/uae-dap
```

- set the dependency to the local project in the *package.json* file
```json
	"dependencies": {
		"uae-dap": "file:../uae-dap",
    }
```

- Add the source mapper plugin for webpack
```shell
npm i -D source-map-loader
```

- install node dependencies
```shell
npm install
```

- add the configuration to *webpack.config.js*

```json
    module: {
        rules: [
            ...
            {
                test: /\.js$/,
                enforce: "pre",
                use: ["source-map-loader"],
            },
        ]
    },
```
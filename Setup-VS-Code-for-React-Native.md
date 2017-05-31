# Visual Studio Code & React Native

This is an instruction for those developers who want to use VS Code for development process.

1. Download and install VS Code from [official website](https://code.visualstudio.com).
2. Open root folder of your project in VS Code.
3. Press `Cmd+P` if you are using Mac or `Ctrl+P` on Windows.
4. Input `ext install` command and press `Enter`.
5. Search for `react native tools` extension (developed by `Visual Studio Mobile Tools`). Then click `Install` button.
6. Search for `flow language support` extension (developed by `flowtype`). Then click `Install` button.
7. Install `ESLint` plugin from Dirk Baeumer.
8. Check that `.babelrc` includes this:
```json
{
    "presets": [
        "react-native"
    ],
    "sourceMaps": true
}
```
9. Ensure that `jsconfig.json` includes this:
```json
{
    "compilerOptions": {
        "target": "es2017",
        "module": "system",
        "sourceMap": true,
        "emitDecoratorMetadata": true,
        "experimentalDecorators": true,
        "removeComments": false,
        "allowSyntheticDefaultImports": true
    },
    "exclude": [
        "node_modules"
    ]
}
```
10. Create `settings.json` file in `.vscode` folder and type this:
```json
{
    "javascript.validate.enable": false,
    "flow.useNPMPackagedFlow": true,
    "eslint.enable": true,
    "eslint.run": "onType"
}
```
11. Add `.vscode` folder to `.gitignore`.
12. Restart VS Code. Now it should work correctly.

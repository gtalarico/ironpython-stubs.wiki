# Visual Studio Code Setup

1. Install the [Python Package](https://marketplace.visualstudio.com/items?itemName=donjayamanne.python). A restart might be required
2. Your settings should include something like this:

```
"python.pythonPath": "C:\\Program Files\\Python27\\python.exe",
"python.autoComplete.extraPaths": ["C:\\Path\\To\\ironpython-stubs\\release\\stubs.min"],
```
The `extraPaths` should point to the `stubs.min` folder.
The `pythonPath` is not required, but you do need to make sure you have a version of python installed on your system.

Please refer to the Package's Docs for additional info con the setup:
https://github.com/DonJayamanne/pythonVSCode
https://github.com/DonJayamanne/pythonVSCode/wiki/Autocomplete-Intellisense 

[Video Walkthrough](https://www.useloom.com/share/72588e78e6cc4d65a8a294b84ed2dee1)

# Images


[![vscode](https://github.com/gtalarico/ironpython-stubs/blob/dev/main/docs/vscode/vscode-demo.gif)](https://raw.githubusercontent.com/gtalarico/ironpython-stubs/dev/main/vscode/vscode-demo.gif)
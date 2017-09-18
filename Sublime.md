# Sublime Setup

1. Make sure the Jedi Package is installed.
2. Make sure autocompletion is working for your default python packages:

![sublime-native](sublime)


3. Configure Sublime Jedi's settings

This tells the autocomplete engine where to "crawl" to find the stub files.

If you have other libraries you would like to add like [rpw](revitpythonwrapper.readthedocs.io/en/latest/),
you cab add multiple paths using a semicolon.
`C:\Path\To\ironpython-stubs\stubs.min` `;` `C:\Path\To\revitpythonwrapper.lib`

```
{
    "python_package_paths": ["C:\\Path\\To\\ironpython-stubs\\stubs.min"],
    "sublime_completions_visibility": "default",
    "auto_complete_function_params": "required",
    "logging_level": "warn",
}
```

### Troubleshooting
1. Make sure the path to the stubs is correct
2. Check your console, see if there are any errors
3. Remove the index to force a rebuild

### Images

![sublime-demo](sublime)
![sublime-settings](sublime)

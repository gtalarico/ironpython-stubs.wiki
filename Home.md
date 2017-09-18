# Why Stubs

When using IronPython with modules loaded through the Common Language Runtime (clr),
the autocomplete engine which runs on regular python, cannot access those non-native modules.

The strategy here is simple: Use IronPython to crawl through these libraries,
and create 'stubs' or ['mock object'](https://en.wikipedia.org/wiki/Mock_object)
Those 'stubs' can then be used by the CPython autocomplete engine.

This repository contains the code to create these stubs, and also stores an
a version of them that can be used by autocomplete-python.

## Setup your Editor
[Atom](https://github.com/gtalarico/ironpython-stubs/wiki/Home/Atom)
[Sublime](https://github.com/gtalarico/ironpython-stubs/wiki/Home/Sublime)
[Visual Studio Code](https://github.com/gtalarico/ironpython-stubs/wiki/Visual-Studio-Code)

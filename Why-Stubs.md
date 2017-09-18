Autocomplete for Python can be quite good and easy to use in full-featured editors like Atom, Visual Studio Code, or Sublime.

The problem comes when you are using IronPython with modules loaded through the
Common Language Runtime (clr); the autocomplete engine runs regular python,
and regular python cannot access those non-native modules.

The strategy here is simple: Use IronPython to crawl through these libraries,
and create 'stubs' or ['mock object'](https://en.wikipedia.org/wiki/Mock_object)
Those 'stubs' can then be used by an autocomplete engine.

This repository contains the code to create the stubs, and also stores an
optimized version of them that can be used by autocomplete-python.
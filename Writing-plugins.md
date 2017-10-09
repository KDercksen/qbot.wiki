## NOTE!!!
`qbot` barely has any defensive code; make sure you follow the next instructions carefully :)

## Extension instructions

Any additional plugin modules should go in the `qbot/plugins` folder, and be named `{plugin name}_plugin.py`. Every file in this folder that complies with this naming convention will be used to discover plugins (subclasses of `BasePlugin`). A module can contain multiple plugin classes, although it's recommended to have each plugin occupy its own module for clarity's sake.

Each plugin has two basic requirements:
- it extends the `qbot.plugins.BasePlugin` class
- it exposes a variable `self.regex_mappings`, which is a dictionary that maps regex patterns to functions.

Every function that is mapped to a regex pattern receives two arguments when it is called: `user` (being the IRC username issuing the command) and `match` (being the [match object](https://docs.python.org/3/library/re.html#match-objects) return by [`re.fullmatch`](https://docs.python.org/3/library/re.html#re.fullmatch)).

Every plugins `__init__` method takes any keyword arguments, containing the contents of the configuration file. This can be used to configure certain values for your plugin (see for example `karma_plugin.py` or `quote_plugin.py` with the `self.filepath` variable coming from the configuration file).

Each plugin included with `qbot` also uses a logger; you're free to (not) do this with any additional plugins. I just feel like it makes life easier when you're trying to find mistakes!
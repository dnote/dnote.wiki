This document contains instructions for the command line interface.

## Change Editor

The following steps document how to change the editor used by Dnote.

1. Open `~/.config/dnote/dnoterc`. It is a yaml file. (In the older versions, it used to be `~/.dnote/dnoterc` 
2. Edit the value for `editor`
3. Save and quit.

## File locations

* `$HOME/.config/dnote/dnoterc` - Dnote configuration
* `$HOME/.local/share/dnote/dnote.db` - The SQLite database file where all Dnote data is stored
* `$HOME/.cache/dnote/` - Cache directory used for temporary files.

Dnote respects XDG base directory specification. You can customize the location of all files created by Dnote using the following environment variables.

* `XDG_CONFIG_HOME` - Replaces $HOME for the location of Dnote configuration file
* `XDG_DATA_HOME` - Replaces $HOME for the location of Dnote database file
* `XDG_CACHE_HOME` - Replaces $HOME for the Dnote cache directory.

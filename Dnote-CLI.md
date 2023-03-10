This document contains instructions for the command line interface.

## File locations

* `$HOME/.config/dnote/dnoterc` - Dnote configuration
* `$HOME/.local/share/dnote/dnote.db` - The SQLite database file where all Dnote data is stored
* `$HOME/.cache/dnote/` - Cache directory used for temporary files.

Dnote respects XDG base directory specification. You can customize the location of all files created by Dnote using the following environment variables.

* `XDG_CONFIG_HOME` - Replaces $HOME for the location of Dnote configuration file
* `XDG_DATA_HOME` - Replaces $HOME for the location of Dnote database file
* `XDG_CACHE_HOME` - Replaces $HOME for the Dnote cache directory.

## Configurations

`$HOME/.config/dnote/dnoterc` contains the following configurations.

* `editor`: the command to be executed for text editor. e.g. `vim`
* `apiEndpoint`: the API endpoint without trailing slash. e.g. `https://api.getdnote.com`

## Commands

Please see https://github.com/dnote/dnote/blob/master/pkg/cli/COMMANDS.md
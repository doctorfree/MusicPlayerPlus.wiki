## Unimported Plugin

The `unimported` plugin allows one to list all files in the library
folder which are not listed in the beets library database, including art
files.

## Command Line Usage

To use the `unimported` plugin, enable it in your configuration (see
`using-plugins`{.interpreted-text role="ref"}). Then use it by invoking
the `beet unimported` command. The command will list all files in the
library folder which are not imported. You can exclude file extensions
or entire subdirectories using the configuration file:

    unimported:
        ignore_extensions: jpg png
        ignore_subdirectories: NonMusic data temp

The default configuration lists all unimported files, ignoring no
extensions.

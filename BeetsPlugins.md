# Beets Plugins Introduction

MusicPlayerPlus installs and configures the
[Beets media library management system](https://beets.io/).
Beets is a powerful and flexible media library management system
and a large part of that power and flexibility is provided by the
very rich Beets plugin system. Plugins extend beets’ core functionality.
They add new commands, fetch additional data during import, provide new
metadata sources, and much more.

MusicPlayerPlus includes many of the Beets plugins that address functionality
related to the MusicPlayerPlus components and use cases. See
https://beets.readthedocs.io/en/stable/plugins/ for more information
on Beets plugins.

## MusicPlayerPlus Beets Plugins

MusicPlayerPlus installs and configures several Beets plugins during the
post-installation initialization performed by `mpcinit`. The following
Beets plugins are installed:

* [duplicates](doc/plugins/duplicates) - adds a new command, `beet duplicates` or `beet dup`
: finds and lists duplicate tracks or albums in your collection

* [edit](doc/plugins/edit)

* [fromfilename](doc/plugins/fromfilename)

* [hook](doc/plugins/hook)

* [importadded](doc/plugins/importadded)

* [info](doc/plugins/info)

* [lyrics](doc/plugins/lyrics)

* [lastgenre](doc/plugins/lastgenre)

* [missing](doc/plugins/missing)

* [mbsync](doc/plugins/mbsync)

* [mpdstats](doc/plugins/mpdstats)

* [smartplaylist](doc/plugins/smartplaylist)

* [mpdupdate](doc/plugins/mpdupdate)

* [unimported](doc/plugins/unimported)

## Usage

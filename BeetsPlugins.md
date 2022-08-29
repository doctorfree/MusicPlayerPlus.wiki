## Beets Plugins Introduction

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

## Table of Contents

1. [MusicPlayerPlus Beets Plugins](#musicplayerplus-beets-plugins)
1. [Beets web plugin](#beets-web-plugin)
1. [Default Beets Configuration](#default-beets-configuration)

## MusicPlayerPlus Beets Plugins

MusicPlayerPlus installs and configures several Beets plugins during the
post-installation initialization performed by `mppinit`. The following
Beets plugins are installed:

* [describe](describe) - attempts to give you the full picture on a single attribute of your library item
    * Usage: `beet describe field_name`
    * Examples:
        * `beet describe bpm`
        * `beet describe genre`
        * `beet describe genre albumartist:'Various Artists'`

* [duplicates](duplicates) - adds a new command, `beet duplicates` or `beet dup`, finds and lists duplicate tracks or albums in your collection
    * Usage: `beet duplicates [QUERY]`
    * Examples:
        * `beet duplicates`
        * `beet duplicates --help`
        * `beet duplicates year:2008`
        * `beet duplicates -k title -k albumartist -k album`

* [edit](edit) - lets you modify music metadata using your favorite text editor
    * Usage: `beet edit QUERY`

* [fetchart](fetchart) -  retrieves album art images from various sources on the Web and stores them as image files
    * Usage: `beet fetchart [OPTIONS] [QUERY]`
    * Examples:
        # Display missing album art for media matching 'beatles'
        * `beet fetchart -q beatles`
        # Fetch missing album art for media matching 'beatles'
        * `beet fetchart beatles`

* [fromfilename](fromfilename) - helps to tag albums that are missing tags altogether but where the filenames contain useful information like the artist and title

* [hook](hook) - lets you run commands in response to events

* [importadded](importadded) - useful when an existing collection is imported and the time when albums and items were added should be preserved

* [info](info) - provides a command that dumps the current tag values for any file format supported by beets
    * Usage: `beet info [PATH|QUERY]`
    * Examples:
        * `beet info /path/to/music.flac`
        * `beet info beatles`
        * `beet info -i 'title,mb_artistid' beatles`

* [lyrics](lyrics) - fetches and stores song lyrics from databases on the Web
    * Usage: `beet lyrics [QUERY]`
    * Examples:
        * `beet lyrics`
        * `beet lyrics magnetic fields`
        * `beet lyrics magnetic fields absolutely cuckoo`

* [lastgenre](lastgenre) - fetches *tags* from [Last.fm](https://last.fm/) and assigns them as genres to your albums and items
    * Usage: `beet lastgenre [QUERY]`

* [missing](missing) - adds a new command, `beet missing` or `beet miss`, which finds and lists, for every album in your collection, which or how many tracks are missing
    * Usage: `beet missing [QUERY]`
    * Examples:
        * `beet missing`
        * `beet missing -a`
        * `beet missing year:2008`
        * `beet ls -a -f '$albumartist - $album: $missing'`

* [mbsync](mbsync) - provides the `beet mbsync` command, which lets you fetch metadata from MusicBrainz for albums and tracks that already have MusicBrainz IDs
    * Usage: `beet mbsync [QUERY]`
    * Examples:
        * `beet mbsync --pretend`

* [mpdstats](mpdstats) - collects statistics about your listening habits from [MPD](https://www.musicpd.org/)
    * Usage: `beet mpdstats`

* [play](play) - allows you to pass the results of a query to a music player in the form of an m3u playlist or paths on the command line
    * Usage: `beet play [QUERY]`
    * Examples:
        * `beet play beatles`
        * `beet play --args -shuffle`

* [playlist](playlist) - use playlists in m3u format
    * Examples:
        * `beet ls playlist:/path/to/someplaylist.m3u`
        * `beet ls playlist:mycoolplaylist`

* [smartplaylist](smartplaylist) - generates smart playlists in m3u format based on beets queries every time your library changes. This plugin is specifically created to work well with [MPD\'s](https://www.musicpd.org/) playlist functionality.
    * Examples:
        * `beet splupdate`
        * `beet splupdate BeatlesUniverse.m3u MyTravelPlaylist`

* [mpdupdate](mpdupdate) - automatically updates [MPD](https://www.musicpd.org/)\'s index whenever you change your beets library

* [unimported](unimported) - list all files in the library folder which are not listed in the beets library database, including art files
    * Usage: `beet unimported`

* [xtractor](xtractor) - obtain low and high level musical information from your songs
    * Usage: `beet xtractor [options] [QUERY...]`
    * Examples:
        * `beet xtractor --force donovan`
        * `beet xtractor -dry-run beatles`

* [yearfixer](yearfixer) - finds the original_year for each of your songs by querying the MusicBrainz database and finding the first release date that is associated with it.
    * Usage: `beet yearfixer [--force] [QUERY...]`
    * Examples:
        * `beet yearfixer donovan`
        * `beet yearfixer -f beatles`

The Beets web plugin is not installed or configured by default. See the next
section for detailed instructions on installing and configuring the web plugin.

* [web](web) - query, browse, and play your music in browsers that support HTML5 audio
    * Usage: `beet web [HOSTNAME] [PORT]`

## Beets web plugin

The Beets web plugin provides a graphical user interface to browse, query,
and play music in a Beets library. It requires the `flask` Python pip module
and a browser that supports HTML5 audio. See the [web plugin manual](web) for
greater detail. What follows are the basics of setting up the Beets web plugin.

Install the flask Python pip module:

```
pip install flask
```

Add the `web` plugin to the list of enabled plugins in
`~/.config/beets/config.yaml` and add a `web` configuration in `config.yaml`.
For example, to use the default web plugin configuration settings but run
the web plugin server on port 8339 instead of 8337 and bind to all interfaces
rather than just 127.0.0.1, add the following `web` configuration in
`~/.config/beets/config.yaml`:

```
web:
    # The server hostname. Set this to 0.0.0.0 to bind to all interfaces.
    # Default: Bind to 127.0.0.1.
    host: 0.0.0.0
    # The server port. Default: 8337.
    port: 8339
    # The CORS allowed origin (see Cross-Origin Resource Sharing (CORS), below).
    # Default: CORS is disabled.
    # cors: no
    # Support credentials when using CORS (see Cross-Origin Resource Sharing (CORS), below).
    # Default: CORS_SUPPORTS_CREDENTIALS is disabled.
    # cors_supports_credentials: no
    # If true, enable reverse proxy support (see Reverse Proxy Support, below).
    # Default: false.
    # reverse_proxy: false
    # If true, includes paths in item objects. Default: false.
    # include_paths: false
    # If true, DELETE and PATCH operations are not allowed. Only GET is permitted.
    # Default: true.
    # readonly: true
```

If you prefer to use the web plugin configuration defaults (bind to 127.0.0.1 with
port 8337) then no `web` configuration section is necessary in `config.yaml`, just
add the `web` plugin to the list of enabled plugins.

To start the Beets web plugin server type `beet web`. To override the `host` and
`port` settings in `config.yaml`, start the Beets web plugin server with
`beet web [HOSTNAME] [PORT]`. For example, to run a Beets web server on localhost
only with Beets web server port 8335, run `beet web localhost 8335`.
To use the Beets web plugin with this example server startup, open a supported
browser and go to http://localhost:8335/

## Default Beets Configuration

Beets plugins are configured in `~/.config/beets/config.yaml`.
The default MusicPlayerPlus Beets `config.yaml` illustrates how
the Beets plugins are configured.

```
directory: ~/Music
library: ~/.config/beets/musiclibrary.db

# Uncomment if you wish to place secret paths/tokens/credentials in
# ~/.config/beets/secrets.yaml
#
#include:
#    - secrets.yaml

import:
    copy: no
    move: yes
    write: yes
    incremental: yes
    quiet: yes
    resume: yes
    from_scratch: yes
    default_action: apply
    detail: yes
    non_rec_action: ask
    duplicate_action: skip
    group_albums: no
    autotag: yes
    bell: no
    log: ~/.config/beets/import.log

plugins:
    - describe
    - duplicates
    - edit
    - fromfilename
    - hook
    - importadded
    - info
    - lyrics
    - lastgenre
    - missing
    - mbsync
    - mpdstats
    - play
    - playlist
    - smartplaylist
    - mpdupdate
    - unimported

mpdstats:
    host: localhost
    port: 6600
    rating: yes
    rating_mix: 0.75

play:
    # The command used to open the playlist. Default: xdg-open
    # Insert $args to use the --args feature.
    #command: mpv $args --playlist
    command: mpc --quiet $args load 
    # If set, emit paths relative to this directory. Default: None.
    #relative_to: ~/Music
    # When using the -a option, the m3u will contain the paths to each track on
    # the matched albums. Enable this option to store paths to folders instead.
    # Default: no.
    #use_folders: no
    # Instead of creating a temporary m3u playlist and then opening it, simply
    # call the command with the paths returned by the query as arguments.
    # Default: no.
    raw: yes
    #  Set the minimum number of files to play which will trigger a warning to
    # be emitted. If set to no, warning are never issued. Default: 100.
    #warning_threshold: 100
    # Set whether or not a UTF-8 Byte Order Mark should be emitted into the m3u
    # file. If you’re using foobar2000 or Winamp, this is needed. Default: no.
    #bom: no

playlist:
  auto: yes
  playlist_dir: ~/.config/mpd/playlists
  relative_to: ~/Music

smartplaylist:
    relative_to: ~/Music
    playlist_dir: ~/.config/mpd/playlists
    forward_slash: no
    playlists:
        - name: 'rating.m3u'
          query: 'rating:0.4..1.0'

#       - name: 'not_played.m3u'
#         query: '-play_count: artist:'

#       - name: beatles.m3u
#         query: 'artist:Beatles'

        - name: 'ween.m3u'
          query: 'artist:Ween'

        - name: 1940s.m3u
          query: 'year:1940..1949'

        - name: 1950s.m3u
          query: 'year:1950..1959'

        - name: 1960s.m3u
          query: 'year:1960..1969'

        - name: 1970s.m3u
          query: 'year:1970..1979'

        - name: 1980s.m3u
          query: 'year:1980..1989'

        - name: 1990s.m3u
          query: 'year:1990..1999'

        - name: 2000s.m3u
          query: 'year:2000..2009'

        - name: 2010s.m3u
          query: 'year:2010..2019'

        - name: 2020s.m3u
          query: 'year:2020..2029'

#       - name: 'ReleasedIn$year.m3u'
#         query: 'year::195(0|1|2|3|4|5|6|7|8|9)'

#       - name: 'ReleasedIn$year.m3u'
#         query: 'year::196(0|1|2|3|4|5|6|7|8|9)'

        - name: 'ReleasedIn$year.m3u'
          query: 'year::197(0|1|2|3|4|5|6|7|8|9)'

#       - name: 'ReleasedIn$year.m3u'
#         query: 'year::198(0|1|2|3|4|5|6|7|8|9)'

#       - name: 'ReleasedIn$year.m3u'
#         query: 'year::199(0|1|2|3|4|5|6|7|8|9)'

#       - name: 'ReleasedIn$year.m3u'
#         query: 'year::200(0|1|2|3|4|5|6|7|8|9)'

#       - name: 'ReleasedIn$year.m3u'
#         query: 'year::201(0|1|2|3|4|5|6|7|8|9)'

#       - name: 'ReleasedIn$year.m3u'
#         query: 'year::202(0|1|2)'

mpd:
    host: localhost
    port: 6600
    rating: yes
    rating_mix: 0.75

match:
    ignored_media: ['Data CD', 'DVD', 'DVD-Video', 'Blu-ray', 'HD-DVD',
                    'VCD', 'SVCD', 'UMD', 'VHS']
    strong_rec_thresh: 0.80
    medium_rec_thresh: 0.50
    max_rec:
        missing_tracks: medium
        #unmatched_tracks: medium
    preferred:
        #countries: ['GB|UK', 'US']
        media: ['CD', 'LP', 'Digital Media|File', 'Cassette']
        original_year: yes

paths:
    default: $albumartist/$year - $albumartist - $album%aunique{}/$track - $artist - $album - $title ($year)
    singleton: $artist/$artist - $album - $title ($year)
    comp: Compilations/$album%aunique{}/$track - $artist - $title ($year)

importadded:
    preserve_mtimes: yes
    preserve_write_mtimes: yes

unimported:
    ignore_extensions: jpg png
    ignore_subdirectories: data tmp

ui:
    color: yes
    colors:
        text_success: green
        text_warning: yellow
        text_error: red
        text_highlight: red
        text_highlight_minor: lightgray
        action_default: turquoise
        action: blue

hook:
  hooks:
    - event: import_begin
      command: /usr/share/musicplayerplus/scripts/beet_log.sh Import begin
    - event: import
      command: /usr/share/musicplayerplus/scripts/beet_log.sh Import end

```

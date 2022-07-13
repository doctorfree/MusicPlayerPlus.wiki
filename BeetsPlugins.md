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

* [describe](describe) - attempts to give you the full picture on a single attribute of your library item

* [duplicates](duplicates) - adds a new command, `beet duplicates` or `beet dup`
: finds and lists duplicate tracks or albums in your collection

* [edit](edit) - lets you modify music metadata using your favorite text editor

* [fromfilename](fromfilename) - helps to tag albums that are missing tags altogether but where the filenames contain useful information like the artist and title

* [hook](hook) - lets you run commands in response to events

* [importadded](importadded) - useful when an existing collection is imported and the time when albums and items were added should be preserved

* [info](info) - provides a command that dumps the current tag values for any file format supported by beets

* [lyrics](lyrics) - fetches and stores song lyrics from databases on the Web

* [lastgenre](lastgenre) - fetches *tags* from [Last.fm](https://last.fm/) and assigns them as genres to your albums and items

* [missing](missing) - adds a new command, `beet missing` or `beet miss`, which finds and lists, for every album in your collection, which or how many tracks are missing

* [mbsync](mbsync) - provides the `beet mbsync` command, which lets you fetch metadata from MusicBrainz for albums and tracks that already have MusicBrainz IDs

* [mpdstats](mpdstats) - collects statistics about your listening habits from [MPD](https://www.musicpd.org/)

* [play](play) - allows you to pass the results of a query to a music player in the form of an m3u playlist or paths on the command line

* [playlist](playlist) - use playlists in m3u format

* [smartplaylist](smartplaylist) - generates smart playlists in m3u format based on beets queries every time your library changes. This plugin is specifically created to work well with [MPD\'s](https://www.musicpd.org/) playlist functionality.

* [mpdupdate](mpdupdate) - automatically updates [MPD](https://www.musicpd.org/)\'s index whenever you change your beets library

* [unimported](unimported) - list all files in the library folder which are not listed in the beets library database, including art files

## Beets Plugin Configuration

Beets plugins are configured in `~/.config/beets/config.yaml`.
The default MusicPlayerPlus Beets `config.yaml` illustrates how
the Beets plugins are configured.

```
directory: ~/Music
library: ~/.config/beets/musiclibrary.db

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
    - playlist
    - smartplaylist
    - mpdupdate
    - unimported

mpdstats:
    host: localhost
    port: 6600
    rating: yes
    rating_mix: 0.75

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

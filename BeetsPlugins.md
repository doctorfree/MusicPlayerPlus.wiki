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

* [smartplaylist](smartplaylist) - generates smart playlists in m3u format based on beets queries every time your library changes. This plugin is specifically created to work well with [MPD\'s](https://www.musicpd.org/) playlist functionality.

* [mpdupdate](mpdupdate) - automatically updates [MPD](https://www.musicpd.org/)\'s index whenever you change your beets library

* [unimported](unimported) - list all files in the library folder which are not listed in the beets library database, including art files

## Beets Plugin Configuration

Beets plugins are configured in `~/.config/beets/config.yaml`.
The following snippet of the default MusicPlayerPlus Beets `config.yaml`
illustrates how some of the Beets plugins are configured.

```
...

plugins: duplicates edit fromfilename hook importadded info lyrics lastgenre missing mbsync mpdstats smartplaylist mpdupdate unimported

smartplaylist:
    relative_to: ~/Music
    playlist_dir: ~/.config/mpd/playlists
    forward_slash: no
    playlists:
        - name: 'rating.m3u'
          query: 'rating:0.4..1.0'

        - name: 'not_played.m3u'
          query: '-play_count: artist:'

        - name: beatles.m3u
          query: 'artist:Beatles'

        - name: 'dylan.m3u'
          query: 'artist:Dylan'

        - name: 'ReleasedIn$year.m3u'
          query: 'year::195(0|1|2|3|4|5|6|7|8|9)'

        - name: 'ReleasedIn$year.m3u'
          query: 'year::196(0|1|2|3|4|5|6|7|8|9)'

        - name: 'ReleasedIn$year.m3u'
          query: 'year::197(0|1|2|3|4|5|6|7|8|9)'

        - name: 'ReleasedIn$year.m3u'
          query: 'year::198(0|1|2|3|4|5|6|7|8|9)'

        - name: 'ReleasedIn$year.m3u'
          query: 'year::199(0|1|2|3|4|5|6|7|8|9)'

        - name: 'ReleasedIn$year.m3u'
          query: 'year::200(0|1|2|3|4|5|6|7|8|9)'

        - name: 'ReleasedIn$year.m3u'
          query: 'year::201(0|1|2|3|4|5|6|7|8|9)'

        - name: 'ReleasedIn$year.m3u'
          query: 'year::202(0|1|2)'

mpd:
    host: localhost
    port: 6600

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

hook:
  hooks:
    - event: import_begin
      command: /usr/share/musicplayerplus/scripts/beet_log.sh Import begin
    - event: import
      command: /usr/share/musicplayerplus/scripts/beet_log.sh Import end
```

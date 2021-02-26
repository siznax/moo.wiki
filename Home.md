Welcome to the 🎷 moo wiki!

* [Install](#install)
* [Startup](#startup)
* [Hotkeys](#hotkeys)
* [Track links](#track-links)

## Install

1. Modify the moo ``BASE`` in 
<a href="https://github.com/siznax/moo/blob/main/Moo/play/config.py">moo/Moo/play/config.py</a>
with the path to your music folder:

     ```python
     BASE ='/Users/steve/Music'
     ```

2. Clone the app:

     ```shell
     $ git clone https://github.com/siznax/moo.git
     ```

3. Link your music folder:

     ```shell
     $ cd moo/Moo/play/static
     $ ln -s ${BASE} ./Moo
     ```


## Startup

1. Run [moo/play.sh](https://github.com/siznax/moo/blob/main/play.sh)

     ```shell
     $ cd moo
     $ ./play.sh
     ```

2. Visit http://localhost:5000 in your browser


## Hotkeys

### Keyboard shortcuts

See
[moo/Moo/play/static/audio.js](https://github.com/siznax/moo/blob/main/Moo/play/static/audio.js)
for details.

* ``0`` play track 10
* ``1-9`` play track 1-9
* ``n`` play next track
* ``p`` play previous track
* ``r`` go to random _album_
* ``t`` play random _track_
* ``up`` play previous track
* ``down`` play next track
* ``right`` play next track
* ``left`` play previous track

### Track links

Hidden under the _tracklist_.

#### Encoder/codec info

* [bitrate] [encoder-version]
* [Safari] Apple Lossless <i>requires Safari</i>
* [FFmpeg] Encoded by <a href="https://ffmpeg.org" target="_blank">FFmpeg</a>
* [iTunes] Encoded by iTunes or <a href="https://music.apple.com/">whatever</a>
* [LAME] Encoded by <a href="https://lame.sourceforge.io/" target="_blank">LAME</a>

#### Music service links

* [Discogs] Go to <a href="https://discogs.com/" target="_blank">Discogs</a> album
* [Genius.com] Go to <a href="https://genius.com/" target="_blank">Genius.com</a> lyrics
* [Internet Archive] Go to <a href="https://archive.org/" target="_blank">Internet Archive</a> search results
* [MusicBrainz] Go to <a href="https://musicbrainz.org/" target="_blank">MusicBrainz</a> release
* [YouTube] Go to <a href="https://youtube.com/" target="_blank">YouTube</a> video
* [Web] Go to web link from media tag


@siznax
Welcome to the 🎷 moo wiki!

* [Install](#install)
* [Startup](#startup)
* [Keyboard shortcuts](#keyboard-shortcuts)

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


## Keyboard shortcuts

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


@siznax
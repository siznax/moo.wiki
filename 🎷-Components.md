Visual components map to [Jinja](https://jinja.palletsprojects.com/) templates.

See [moo/Moo/play/templates/](https://github.com/siznax/moo/tree/main/Moo/play/templates)

* **album** - displays selected album cover, audio controls, tracklist and metadata
* **artists** - displays artists/count from selected albums
* **clock** - displays system clock time every second
* **covers** - displays selected album covers
* **footer** - displays application name and version
* **genres** - displays genres/count from albums selected
* **header** - displays facet, alpha, and genre buttons
* **index** - displays header and selected albums
* **metadata** - displays table of _normalized_ media tags for current track
* **tracklist** - displays table of _normalized_ media tags for current track

Buttons

* **facet-buttons** - display and link to albums, artists, genres, years, and formats buttons
* **alpha-buttons** - display ``A-Z`` links to artists from all albums
* **genre-buttons** - displays ``GENRE_BUTTONS`` from ``moo/Moo/play/config.py``
* **station-buttons** - displays ``STATIONS`` buttons from ``moo/Moo/play/config.py``
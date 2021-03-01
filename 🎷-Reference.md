The objects below should be used as described in our code:

1. [moo/Moo/play/app.py](https://github.com/siznax/moo/tree/main/Moo/play/app.py)
2. [moo/Moo/play/lib.py](https://github.com/siznax/moo/tree/main/Moo/play/lib.py)
4. [moo/Moo/play/tags.py](https://github.com/siznax/moo/blob/main/Moo/play/tags.py)
3. [moo/Moo/play/templates/](https://github.com/siznax/moo/tree/main/Moo/play/templates)

Base objects

* **app** - python Flask application with default web server
* **album** - map of album attributes (``dict``)
* **aldex** - minimal map of album data (``dict``)
* **alkey** - file path of an ``album`` (``string``)
* **artists** - map of album artist names and count (``dict``)
* **base** - file path of music library (``string``)
* **genres** - map of album genre labels and their counts (``dict``)
* **index** - list of ``alkeys`` (list of ``Path``)
* **mtags** - _normalized_ audio file media tags (APE, ID3, etc.) (``dict``)
* **results** - index of albums selected by search results (list of ``Path``)
* **track** - data describing a single audio file (``dict``)

Configuration

* **config** - application constants (``file``)
* **labels** - labels defined for _genre-buttons_ (config ``file``)
* **names** - names defined for _artist-buttons_ (config ``file``)
* **stations** - user-defined map of radio station names and URLs for _station-buttons_ (config ``file``)

Persistent data

* **hearts** - persistent list of "hearted" albums and tracks (flat ``file``)
* **history** - persistent map of tracks and played count (JSON ``file``)
* **settings** - persistent option values (browser ``cookie``)
* **stars** - persistent list of "starred" albums and tracks (flat ``file``)
* **videos** - persistent map of album or artist video URLs (JSON ``file``)
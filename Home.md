🎷 ``moo`` is a simple and powerful browser music player for everyone. [Why?](https://github.com/siznax/moo/wiki/Why)

Follow [@mooznax](https://twitter.com/mooznax) for screen caps

:warning: basic [shell](https://en.wikipedia.org/wiki/Shell_(computing)) skills required

:warning: requires [Python 3](https://github.com/siznax/moo/wiki/Contribute) 🐍

## Install

1. Open a shell and clone ``moo``

     ```shell
     $ git clone https://github.com/siznax/moo.git
     ```

2. Install ``moo`` dependencies

     ```shell
     $ cd moo
     $ python3 setup.py
     ```

3. Set ``BASE`` to your music folder (at any level) in
   <a href="https://github.com/siznax/moo/blob/main/Moo/play/config.py">moo/Moo/play/config.py</a>

     ```shell
     $ cd Moo/play
     # edit config.py
     ```

     ```python
     BASE ='/Users/steve/Music'
     ```

4. Create a symbolic link to your music for ``moo``

     ```shell
     $ cd static
     $ ln -s ${BASE} ./Moo
     ```

## Start ``moo``

Run [moo/play.sh](https://github.com/siznax/moo/blob/main/play.sh)

```shell
$ cd moo
$ ./play.sh
```

Visit http://localhost:5000 in your browser

:sunglasses: Rock on!

:bulb: Pro tip: just keep mashing the ``r`` key (for a random album) until you're happy
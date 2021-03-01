🎷 ``moo`` is a simple and powerful browser music player for everyone. [Why?](https://github.com/siznax/moo/wiki/Why)

Follow [@mooznax](https://twitter.com/mooznax) for ``moo`` fun

## Install

:warning: Basic [shell](https://en.wikipedia.org/wiki/Shell_(computing)) skills required

:warning: [Python 3](https://github.com/siznax/moo/wiki/Contribute) 🐍 required

1. Open a shell and clone ``moo``

     ```shell
     $ git clone https://github.com/siznax/moo.git
     ```

2. Install ``moo`` dependencies

     ```shell
     $ cd moo
     $ python3 setup.py
     ```

3. Set ``BASE`` to your music folder (at any level) in [config.py](https://github.com/siznax/moo/blob/main/Moo/play/config.py)
   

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

Visit http://localhost:5000 in your browser and rock on :sunglasses:

:bulb: Pro-tip: Just keep mashing the ``r`` key (for a random album) until you're happy
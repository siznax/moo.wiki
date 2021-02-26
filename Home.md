Welcome to the 🎷 ``moo`` wiki! 

``moo`` is a browser music player for everyone. 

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

😎
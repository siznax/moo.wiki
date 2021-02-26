Welcome to the 🎷 ``moo`` wiki! 

``moo`` is a simple and powerful browser music player for everyone. 

* [Install](#install)
* [Startup](#startup)
* [Keyboard shortcuts](#keyboard-shortcuts)

## Install

1. Open a shell and clone ``moo``

     ```shell
     $ git clone https://github.com/siznax/moo.git
     ```

2. Point ``BASE`` to your music folder (at any level)
   <a href="https://github.com/siznax/moo/blob/main/Moo/play/config.py">moo/Moo/play/config.py</a>


     ```python
     BASE ='/Users/steve/Music'
     ```

3. Create a symbolic link your music folder in ``moo``

     ```shell
     $ cd moo/Moo/play/static
     $ ln -s ${BASE} ./Moo
     ```


## Start ``moo``

    Run [moo/play.sh](https://github.com/siznax/moo/blob/main/play.sh)

     ```shell
     $ cd moo
     $ ./play.sh
     ```

Visit http://localhost:5000 in your browser

😎 Rock on!
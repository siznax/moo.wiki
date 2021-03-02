:warning: Basic [shell](https://en.wikipedia.org/wiki/Shell_(computing)) skills required

:warning: Some [git](https://git-scm.com/doc) skills required

* See [Forking projects](https://guides.github.com/activities/forking/)

:warning: [Python 3](https://github.com/siznax/moo/wiki/Contribute) 🐍 required

```shell
$ which python3
/usr/local/bin/python3
```

If you do not have ``python3`` installed anywhere, see 
[_The Hitch-Hiker's Guide To Python_](https://docs.python-guide.org/starting/installation/)
to learn how to properly install Python 3.

### Mac OS X


1. Install **Apple Command Line Tools** to build python

   Accept license and install Xcode

     ```shell
     $ sudo xcode-select install
     ```

2. Install `python` with **Homebrew**

     ```shell
     $ brew install python
     ```

     ```shell
     $ which python3
     /usr/local/bin/python3
     ```

     ```shell
     $ python3 --version
     Python 3.9.1
     ```

     ```shell
     $ python3 -m site --user-base
     /Users/steve/Library/Python/3.9
     ```

3. Ensure `pip3` **package installer** is available

    Note: I had a copy of `/usr/local/bin/pip` that I had to remove—maybe from a previous installation(?)

     ```shell
     $ which pip3
     /usr/local/bin/pip
     ```

     ```shell
     $ pip3 --version
     pip 20.3.1 from 
     /usr/local/lib/python3.9/site-packages/pip (python 3.9)
     ```

4. Install `virtualenv` **dependency manager** to isolate your
   python apps from other environments

     ```shell
     $ pip3 install virtualenv virtualenvwrapper
     ```

     ```shell
     $ virtualenv --version
     virtualenv 20.2.2 from
     /usr/local/lib/python3.9/site-packages/virtualenv/__init__.py
     ```

5. Create a `venv` for your project

     ```shell
     $ mkvirtualenv --python=`which python3` moo
     ```

     ```shell
     [moo]$ which python
     /Users/steve/.virtualenvs/moo/bin/python
     ```

     ```shell
     [moo]$ python --version
     Python 3.9.1
     ```

    To remove a ``venv``:

     ```shell
     [moo]$ deactivate
     $ rmvirtualenv moo
     ```

6. Work on project:

     ```shell
     $ workon moo
     [moo]$ 
     ```

### Windows

TBD

### Linux

TBD—but should be a lot like Mac OS X (which is [a unix-like OS](https://en.wikipedia.org/wiki/Darwin_(operating_system)))
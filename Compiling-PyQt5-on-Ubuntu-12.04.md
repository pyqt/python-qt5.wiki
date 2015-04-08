This guide provides basic instructions on getting PyQt5 compiled on Ubuntu 12.04 x64 for Python 2.7

### Prerequisites

To complete this compilation, there are three files which you'll need.

1. [`Qt 5.3.1`][qt]
2. [`sip-4.16.5`][sip]
3. [`PyQt 5.3.2`][pyqt]

> 5.4 was recently released, and it's quite likely that the process is identical to compiling 5.3.1, but I have yet to give it a try.

[sip]: http://sourceforge.net/projects/pyqt/files/sip/sip-4.16.5/sip-4.16.5.tar.gz
[pyqt]: http://sourceforge.net/projects/pyqt/files/PyQt5/PyQt-5.3.2/PyQt-gpl-5.3.2.tar.gz/download
[qt]: http://download.qt.io/archive/qt/5.3/5.3.1/qt-opensource-linux-x64-5.3.1.run

### Installation

1. Install Qt

 ![image](https://cloud.githubusercontent.com/assets/2152766/5592434/d2aa20f6-91c6-11e4-9aff-f569c9b68308.png)

 ```bash
# First turn the newly downloaded file into an executable
$ chomd +x qt-opensource-linux-x64-5.3.1.run
$ ./qt-opensource-linux-x64-5.3.1.run
```

2. Install Dependencies

 ```bash
# Install C++ compiler for Make
$ sudo apt-get install build-essential

# Install Python source
$ sudo apt-get install python-dev

# Install PyQt-specific libraries for Ubuntu
$ sudo apt-add-repository ppa:ubuntu-sdk-team/ppa
$ sudo apt-get update
$ sudo apt-get install qtdeclarative5-dev
```

3. Compile SIP

  ```bash
$ tar xvzf sip-4.16.5.tar.gz
$ cd sip-4.16.5
$ python configure.py
$ make
$ sudo make install
```

4. Compile PyQt

  ```bash
$ cd ..
$ tar xvzf PyQt-gpl-5.3.2.tar.gz
$ cd PyQt-gpl-5.3.2

# This takes a minute or two.
#
# --qmake: Tell compiler about location of Qt binaries
# --sip-incdir: Tell compiler about location of sip library
$ python configure.py --qmake ~/Qt5.3.1/5.3/gcc_64/bin/qmake --sip-incdir ../sip-4.16.5/siplib

# The PyQt makefile assumes the Python libraries that we just installed
# to be located in a different location than what Ubuntu has chosen to
# store them. We'll symlink the actual location into the assumed location.
$ sudo ln -s /usr/include/python2.7 /usr/local/include/python2.7

# Now we can run make.
# Note: This could potentially take an hour or two.
$ make

# This takes less than a minute
$ sudo make install
```

### Testing

PyQt should now be accessible from the version of Python you first ran `configure.py` with.

```python
>>> import sys
>>> from PyQt5 import QtWidgets
>>> app = QtWidgets.QApplication(sys.argv)
>>> button = QtWidgets.QPushButton("Hello, World!")
>>> button.setFixedSize(100, 50)
>>> button.show()
>>> app.exec_()
```

If this produces a new window with a single button in it, you're good to go!

If not, you can contact me at [marcus@abstractfactory.io](mailto:marcus@abstractfactory.io).

#### References

- [Plashless blog](http://plashless.wordpress.com/2014/03/26/building-pyqt5-for-python2-7-on-a-clean-ubuntu-13-10-build-machine/)
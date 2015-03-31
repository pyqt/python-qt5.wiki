To install PyQt5 on your system you will need.

1. [Python](https://www.python.org/ftp/python/2.7.9/python-2.7.9.amd64.msi)
2. [Git](http://git-scm.com/download/win)

<br>
<br>
<br>

# Installation

This will install PyQt5 into a local directory.

```bash
$ cd c:\github
$ git clone https://github.com/pyqt/python-qt5.git
$ cd python-qt5
$ python -c "import util;util.createqtconf()"
```

**Install globally**

To use PyQt5, you will either need to append the `\python-qt5` directory to your `PYTHONPATH` **or** install it globally like this.

```bash
$ python setup.py install
```

<br>
<br>
<br>

# Test
 ```bash
$ set PYTHONPATH=c:\github\python-qt5  # Only if you cloned
$ python
>>> import sys
>>> from PyQt5 import QtWidgets
>>> app = QtWidgets.QApplication(sys.argv)
>>> button = QtWidgets.QPushButton("Hello")
>>> button.setFixedSize(400, 400)
>>> button.show()
>>> app.exec_()
```

<br>
<br>
<br>

# Bugs

Python Qt5 is fully encapsulated and requires no further tweaking. If this isn't true for you, that is a bug and you may [submit an issue][issue] or [pull-request with a fix][pr].

[pr]: https://github.com/pyqt/python-qt5/pulls
[issue]: https://github.com/pyqt/python-qt5/issues
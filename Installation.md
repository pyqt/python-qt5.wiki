To install PyQt5 on your system you will need.

1. [Python](https://www.python.org/ftp/python/2.7.9/python-2.7.9.amd64.msi)
2. [Git](http://git-scm.com/download/win)

<br>
<br>
<br>

# Installation

You've got two options.

**A) Pip from GitHub**

Pip will install python-qt5 into your `site-packages` directory.

```bash
$ pip install git+https://github.com/pyqt/python-qt5.git
```

**B) Clone from GitHub**

Cloning allows you to install python-qt5 anywhere.

```bash
$ cd c:\github
$ git clone https://github.com/pyqt/python-qt5.git
$ cd python-qt5
$ python -c "import util;util.createqtconf()"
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
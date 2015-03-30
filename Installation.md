You have two options for getting PyQt5 installed on your system.

1. Install from PyPI
2. Clone from GitHub

<br>
<br>
<br>

## PyPI installation

To install via PyPI, simply run `pip`.

```bash
$ pip install python-qt5
```

<br>
<br>
<br>

## Clone from GitHub

Alternatively, you may choose to clone from GitHub.

```bash
$ cd c:\github
$ git clone https://github.com/pyqt/python-qt5.git
```

<br>

**Initializing Python**

Pip automatically creates a `qt.conf` file in your Python directory, Qt needs this in order to run successfully. We'll need to create it by hand.

1. In your Python directory - e.g. `c:\Python27`

2. Create a `qt.conf`

3. With this.

 ```bash
[Paths]
Prefix = c:/github/python-qt5/PyQt5
Binaries = c:/github/python-qt5/PyQt5
```

4. Make sure to only use *forward slashes* (/) and no back slashes (\\).

4. Where each path must point to the `PyQt5` subdirectory of where you cloned.

5. Now you can append the repository to your `PYTHONPATH`

 ```bash
$ set PYTHONPATH=c:\github\python-qt5
$ python
>>> import sys
>>> from PyQt5 import QtWidgets
>>> app = QtWidgets.QApplication(sys.argv)
>>> button = QtWidgets.QPushButton("Hello")
>>> button.setFixedSize(400, 400)
>>> button.show()
>>> app.exec_()
```

Python Qt5 is fully encapsulated and requires no further tweaking. If this isn't true for you, that is a bug and you may [submit an issue][issue] or [pull-request with a fix][pr].

[pr]: https://github.com/pyqt/python-qt5/pulls
[issue]: https://github.com/pyqt/python-qt5/issues
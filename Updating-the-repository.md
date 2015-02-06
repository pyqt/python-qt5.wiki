This document is intended for contributors who wishes to update or modify this repository.

<br>
<br>
<br>

# Setup

Before we get started, let's make sure we're on the same page.

- You are running a 64-bit version of Windows 7 or above
- You have downloaded and installed [Visual Studio 2013][vs]
- You have downloaded and installed the [MSVC 2013 version of Qt][Qt]
- You have downloaded and installed [Python 2.7.9 x86-64][python]
- You have downloaded and extracted [sip][] and [PyQt5][]
- You can run Python by typing `python` from your command prompt
- You are in the parent directory of the extracted sip and PyQt5 distributions.

 ```cmd
$ cd %HOMEPATH%\Downloads\
```

[python]: https://www.python.org/ftp/python/2.7.9/python-2.7.9.amd64.msi
[vs]: http://www.visualstudio.com/
[Qt]: http://www.qt.io/download-open-source/
[sip]: http://www.riverbankcomputing.com/software/sip/download
[PyQt5]: http://www.riverbankcomputing.com/software/pyqt5/download

<br>
<br>
<br>

# Compilation

Head on over to your terminal and let's get compiling.

> Please note that the compilation can take over an hour to finish.

<br>

#### Compiling Sip

```bash
# Setup Visual C++ x64
$ "c:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\amd64\vcvars64.bat"
$ cd sip-4.16.5
$ python configure.py
$ nmake
$ nmake install
```

<br>

#### Compiling PyQt5

```bash
$ cd ..\PyQt-gpl-5.4
# This part requires that the Qt binaries are on your PATH
$ set PATH=%PATH%;C:\Qt\5.4\msvc2013_64\bin
$ python configure.py
$ nmake
$ nmake install
```

<br>

Several minutes later, you should have a working copy of PyQt5 and sip in your Python's site-packages directory.

```cmd
c:\Python27\Lib\site-packages\PyQt5
```

<br>

#### Testing to be sure

```cmd
$ python
>>> import sys
>>> from PyQt5 import QtWidgets
>>> app = QtWidgets.QApplication(sys.argv)
>>> button = QtWidgets.QPushButton("Hello")
>>> button.setFixedSize(200, 200)
>>> button.show()
```

You should be seeing a window with a single clickable button in it.

<br>
<br>
<br>

# Bundling

Now for the tricky part. Qt, and therefore PyQt, have a number of requirements on the environment in which it is to be run.

Right off the bat, you'll notice that if you run run the same test from above in a *new* terminal, it will fail.

```python
>>> from PyQt5 import QtWidgets
ImportError: DLL load failed: The specified module could not be found.
```

This is due to the environment we set up prior to compiling. At the end of this part, we would like to be able to distribute PyQt5 as a single self-contained folder to any computer with no strings attached.

<br>

#### Bundling binaries

The first and most obvious fact is that we need to include the Qt binaries into the distribution. PyQt cannot work without the original Qt binaries.

We can prove this by including the binaries to the `PATH` and running the above test again.

```cmd
$ set PATH=%PATH%;C:\Qt\5.4\msvc2013_64\bin
$ python
>>> import sys
>>> from PyQt5 import QtWidgets
>>> app = QtWidgets.QApplication(sys.argv)
>>> button = QtWidgets.QPushButton("Hello")
>>> button.setFixedSize(200, 200)
>>> button.show()
```

The `\bin` directory is however very large, how do we know which ones to include? I'm glad you asked. In a nutshell, we need *all* of them, except for..

- Files ending with "d.dll"
- Files ending with ".pdb"

Let's copy them all over and run this snipped to clean up.

- [clean_binaries.py](https://gist.github.com/mottosso/042043b9680ca88c225e)

From your terminal.

```cmd
$ cd c:\Python27\Lib\site-packages\PyQt5
$ python clean_binaries.py
...
Removing .\Qt5Widgetsd.dll
Removing .\Qt5Widgetsd.pdb
Removing .\Qt5WinExtrasd.dll
Removing .\Qt5WinExtrasd.pdb
Removing .\Qt5Xmld.dll
Removing .\Qt5Xmld.pdb
Removing .\Qt5XmlPatternsd.dll
Removing .\Qt5XmlPatternsd.pdb
Finished
```

<br>

#### Testing

With that out of the way, let's test it.

```cmd
$ python
>>> import sys
>>> from PyQt5 import QtWidgets
>>> app = QtWidgets.QApplication(sys.argv)
>>> button = QtWidgets.QPushButton("Hello")
>>> button.setFixedSize(200, 200)
>>> button.show()
```

Excellent. What's next? 

<br>

#### Qt Platform Abstraction

New in Qt 5 is the QPA, or Qt Platform Abstraction. Because of this, we now need to bundle the relevant platform-specific binaries as well.

**Read more about QPA here**

- http://doc.qt.io/qt-5/qpa.html

<br>

#### Visual C++ Redistributable

There is another dependency that comes to us from Visual Studio-land. And that is the Visual C++ Redistributable.

```cmd
msvcr120.dll
msvcp120.dll

# Located in
C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\redist\x64\Microsoft.VC120.CRT
```

To prove this, boot up clean workstation. Ideally one without anything installed. Copy your distribution over and run the test from above.

<br>
<br>
<br>

# THIS GUIDE IS NOT COMPLETE

<br>
<br>
<br>

1. Include original source (required by the LGPL license)
2. How to compile
3. How to bundle
4. How to trigger a PyPI build (via travis, currently)

<br>
<br>
<br>

## Upload to PyPI

Once the repository is in a *working state*, it's time to upload onto PyPI.

1. Make sure your distribution works.
1. Increment the version number within [`__init__.py`][version] tag the current commit with the current version number; e.g. 0.1.8.

 ```python
 # Expose versions
 version_info = (0, 1, 8) # Increment this
 ```

 - For *small fixes* and *updates*, increment the `patch` component; e.g. `8` in this case.
 - For updates to the *PyQt5* or *Qt* distribution, increment the `minor` component; e.g. `1` in this case.
 - For updates that make distributions *incompatible* between each other, increment the `major` component, `0` in this case.
 - In general, follow the [Semantic Versioning scheme][semver]

2. Update the **Qt** and **PyQt5** version numbers with those you use to compile.

  ```python
  pyqt_version_info = (5, 3, 2) # Update this
  qt_version_info = (5, 3, 1) # And this
  ```

2. Commit to GitHub
3. Tag the release *using the version as name*. Once tagged, Travis will automatically upload to PyPI.
 
 > See [Releases][] for reference.


[pip]: http://stackoverflow.com/questions/20101834/pip-install-from-github-repo-branch
[version]: https://github.com/pyqt/python-qt5/blob/master/PyQt5/__init__.py#L34
[Releases]: https://github.com/pyqt/python-qt5/releases
[semver]: http://semver.org/
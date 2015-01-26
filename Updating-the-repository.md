*Steps to reproduce the current state of the repository*

1. Include original source (required by the LGPL license)
2. How to compile
3. How to bundle
4. How to trigger a PyPI build (via travis, currently)

## Upload to PyPI

Once the repository is in a *working state*, it's time to upload onto PyPI.

> WARNING: Make sure all is well before you upload, as updating versions on PyPI is quite tedious and it's good to ensure that all versions in there are fully functional, in case anyone would like to downgrade or use custom versions. You can install locally via `pip` directly from GitHub to test things out, see [here][pip] for more information on how to do that.

1. Increment the version number within [`__init__.py`][version] tag the current commit with the current version number; e.g. 0.1.8.

 ```python
 # Expose versions
 version_info = (0, 1, 8) # Increment this
 ```

 - For **small fixes** and **updates**, increment the `patch` component; e.g. `8` in this case.
 - For updates to the **PyQt5** or **Qt** distribution, increment the `minor` component; e.g. `1` in this case.
 - For updates that make distributions **incompatible** between each other, increment the `major` component, `0` in this case.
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
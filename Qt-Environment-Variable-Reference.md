**Table of contents**

- [QT_QPA_PLATFORM_PLUGIN_PATH](#qt-qpa-platform-plugin-path)
- [QT_PLUGIN_PATH](#qt-plugin-path)
- [QML_IMPORT_PATH](#qml-import-path)
- [QML2_IMPORT_PATH](#qml2-import-path)

**Legend**

```yaml
<QT_DIR>: Absolute path to Qt binaries
```

<br>
<br>
<br>

#### QT_QPA_PLATFORM_PLUGIN_PATH

Point specifically to platform plugins.

```yaml
Applies to: Qt 5
Example: <QT_DIR>/plugins/platforms
```

<br>
<br>

#### QT_PLUGIN_PATH
Point to pre-defined hierarchy of plugins.

```yaml
Applies to: Qt 5
Example: <QT_DIR>/plugins
Example content:
    /accessible
    /audio
    /bearer
    /designer
    /iconengines
    /imageformats
    /mediaservice
    /platforms
    /playlistformats
    /position
    /printsupport
    /PyQt5
    /qml1tooling
    /qmltooling
    /sensorgestures
    /sensors
    /sqldrivers
```

<br>
<br>

#### QML_IMPORT_PATH

Absolute path of QtQuick 1 libraries.

```yaml
Applies to: QtQuick 1
Example: <QT_DIR>/qml
Example content:
    /qminimal.dll
    /qoffscreen.dll
    /qwindows.dll
```

<br>
<br>

#### QML2_IMPORT_PATH

Absolute path of QtQuick 2 libraries.

```yaml
Applies to: QtQuick 2
Example: <QT_DIR>/qml
Example content:
    /Enginio
    /Qt
    /QtBluetooth
    /QtGraphicalEffects
    /QtMultimedia
    /QtNfc
    /QtPositioning
    /QtQml
    /QtQuick
    /QtQuick.2
    /QtSensors
    /QtTest
    /QtWebKit
    /QtWinExtras
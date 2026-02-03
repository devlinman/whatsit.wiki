## This is document is meant for educational purposes. To understand dependencies and linked libraries.
 
- Check libraries using:
```
$ ldd /path/to/binary
```
- Only do this with trusted binaries.
- Check packages that own those libraries like so:

```
$ pacman -Qo /usr/lib/libQt6Core.so.6
/usr/lib/libQt6Core.so.6 is owned by qt6-base 6.10.2-1
```
### Not every item listed by `ldd` is a real dependency. Most of the libraries are made available by your distribution.

## v5.0.0

```
===== QT Dependencies =====
libQt6Core.so.6 is owned by qt6-base 6.10.2-1
libQt6DBus.so.6 is owned by qt6-base 6.10.2-1
libQt6Gui.so.6 is owned by qt6-base 6.10.2-1
libQt6Network.so.6 is owned by qt6-base 6.10.2-1
libQt6OpenGL.so.6 is owned by qt6-base 6.10.2-1
libQt6PrintSupport.so.6 is owned by qt6-base 6.10.2-1
libQt6WaylandClient.so.6 is owned by qt6-base 6.10.2-1
libQt6Widgets.so.6 is owned by qt6-base 6.10.2-1
libQt6QmlMeta.so.6 is owned by qt6-declarative 6.10.2-1
libQt6QmlModels.so.6 is owned by qt6-declarative 6.10.2-1
libQt6Qml.so.6 is owned by qt6-declarative 6.10.2-1
libQt6QmlWorkerScript.so.6 is owned by qt6-declarative 6.10.2-1
libQt6Quick.so.6 is owned by qt6-declarative 6.10.2-1
libQt6QuickWidgets.so.6 is owned by qt6-declarative 6.10.2-1
libQt6Positioning.so.6 is owned by qt6-positioning 6.10.2-1
libQt6WebChannel.so.6 is owned by qt6-webchannel 6.10.2-1
libQt6WebEngineCore.so.6 is owned by qt6-webengine 6.10.2-1
libQt6WebEngineWidgets.so.6 is owned by qt6-webengine 6.10.2-1 

===== KF Dependencies =====
libKF6BreezeIcons.so.6 is owned by breeze-icons 6.22.0-1
libKF6Archive.so.6 is owned by karchive 6.22.0-1
libKF6ColorScheme.so.6 is owned by kcolorscheme 6.22.0-1
libKF6ConfigCore.so.6 is owned by kconfig 6.22.0-1
libKF6ConfigGui.so.6 is owned by kconfig 6.22.0-1
libKF6GuiAddons.so.6 is owned by kguiaddons 6.22.1-1
libKF6I18n.so.6 is owned by ki18n 6.22.0-1
libKF6IconThemes.so.6 is owned by kiconthemes 6.22.0-1
libKF6IconWidgets.so.6 is owned by kiconthemes 6.22.0-1
libKF6Notifications.so.6 is owned by knotifications 6.22.0-1
libKF6StatusNotifierItem.so.6 is owned by kstatusnotifieritem 6.22.0-1
libKF6WidgetsAddons.so.6 is owned by kwidgetsaddons 6.22.0-1
libKF6WindowSystem.so.6 is owned by kwindowsystem 6.22.0-1
```
### There will be many other items listed, like `wayland`, `curl`, `dbus`, etc.
- We focus only on Qt6 and KF6 dependencies.

- The following seem to be the most appropriate set of dependencies:
```
  qt6-base
  qt6-webengine

  kwidgetsaddons
  kstatusnotifieritem
  kiconthemes
  kconfig
  knotifications
```



### Lines from `CMakeLists.txt`
```
target_link_libraries(whatsit PRIVATE
    Qt6::Widgets
    Qt6::WebEngineWidgets
    Qt6::WebEngineCore

    KF6::ConfigCore
    KF6::Notifications
    KF6::StatusNotifierItem
    KF6::WidgetsAddons
    KF6::IconThemes
    KF6::IconWidgets
)
```

- You will notice that they match.... more or less. So, rest assured, this app will work on most modern, mainstream linux distributions, given that the above mentioned explicit dependencies are satisfied.

- Took some detective work to uncover that `KF6::IconWidgets` is made available when finding package `KF6IconThemes`.

- Check this [link to KDE source](https://download.kde.org/stable/frameworks/), download the source and see for yourself.
```
# I used ripgrep
$ rg IconWidgets
```

- For those that wish to use the app on other distributions, this document is hopefully, helpful.

### PKGBUILD
- Previous PKGBUILDs were missing some dependencies. 
- It is updated from `v5.0.1`.

## One-liner

```
pacman -S qt6-base qt6-webengine kwidgetsaddons kstatusnotifieritem kiconthemes kconfig knotifications
```

## If there were any lingering doubts about dependency management, they should be cleared now...
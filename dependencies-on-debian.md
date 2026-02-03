# This is just an experimental list...

+ checking here: [[https://packages.debian.org/source/trixie/]]

| Arch pkg         | Arch version | Debian pkg            | Debian version (Trixie stable) |
|------------------|-------------|------------------------|--------------------------------|
| **QT**           |             |                        |                                |
|                  |             |                        |                                |
| qt6-base         | 6.10.2-1    | qt6-base-dev           | 6.8.2+dfsg-9+deb13u1           |
| qt6-webengine    | 6.10.2-1    | qt6-webengine-dev      | 6.8.2+dfsg-4                   |
|                  |             |                        |                                |
| **KDE Frameworks** |           |                        |                                |
|                  |             |                         |                               |
| kwidgetsaddons   | 6.22.0-1    | libkf6widgetsaddons-dev | 6.13.0-1                      |
| kstatusnotifieritem | 6.22.0-1 | libkf6statusnotifieritem-dev | 6.13.0-1                 |
| kiconthemes      | 6.22.0-1    | libkf6iconthemes-bin   | 6.13.0-2                       |
| kconfig          | 6.22.0-1    | libkf6config-dev       | 6.13.0-2                       |
| knotifications   | 6.22.0-1    | libkf6notifications-dev | 6.13.0-1                      |


# Build dependencies
```
sudo apt install \
  build-essential cmake git \
  qt6-base-dev qt6-webengine-dev \
  extra-cmake-modules \
  libkf6config-dev \
  libkf6notifications-dev \
  libkf6statusnotifieritem-dev \
  libkf6widgetsaddons-dev \
  libkf6iconthemes-dev
```


# Runtime dependencies?
```
sudo apt install \
  libqt6core6 libqt6gui6 libqt6widgets6 libqt6network6 libqt6dbus6 \
  libqt6opengl6 libqt6printsupport6 \
  libqt6webenginecore6 libqt6webenginewidgets6 libqt6webenginequick6 \
  libqt6webchannel6 \
  libkf6configcore6 libkf6notifications6 libkf6statusnotifieritem6 \
  libkf6widgetsaddons6 libkf6iconthemes6 \
  qt6-wayland hicolor-icon-theme xdg-utils
```

# Build from Source using `git`
## Prerequisites
### Requirements
+ Linux
+ Qt >= 6.2
+ C++17 compatible compiler

### Dependencies
- The following packages are needed as the app links to libraries provided by these packages.
- These are Arch package names, available from Arch repos and the AUR. The package names may differ for other distros.
```
  'qt6-base'
  'qt6-webengine'

  'kconfig'
  'knotifications'
  'kstatusnotifieritem'
  'kwidgetsaddons'
  'kiconthemes'
```
### Make deps
```
  'cmake'
  'git'
  'extra-cmake-modules'
  'ninja' # (If building with ninja. CMake will default to Make otherwise.)
```
+ Use something like:
```
$ pacman -S <DEPENDENCY_PACKAGE_NAMES>
```
+ Check [[dependencies on Arch]] page for more information.

## Build
### Using CMake & Make (Old way)
+ We used to use this way previously for versions `<=5.0.0`
```
$ git clone https://github.com/devlinman/whatsit
```
```
$ cd whatsit    # project root
```
+ Make sure you are in the repository root.
```
$ mkdir build
```
```
$ cd build
```
```
$ cmake ..
```
#### Optional CMake Flags:
+ Build with release flags:
```
$ cmake .. -DCMAKE_BUILD_TYPE=Release
```
```
$ make -j$(nproc)    # (To build using all processors)
```
#### Install the App.
```
$ sudo make install
```

#### Uninstall using Make
+ You must have built the app and installed it first...

```
$ cd build
```
```
sudo make uninstall
```

### Using `ninja` 
+ Current PKGBUILD uses this way.
+ Make sure `ninja` is installed.
```
$ git clone https://github.com/devlinman/whatsit
```
```
cd whatsit    # project root
```
+ Do NOT cd into `build` directory.
+ Run this from project root.
+ Build using Release flags and ninja:
```
$ cmake -B build -S . \
    -GNinja \
    -DCMAKE_BUILD_TYPE=Release
```
```
$ cmake --build build

```
#### Install the App
```
$ sudo cmake --install build
```
+ Using optional environment variable - `DESTDIR`, you can install to any folder you like. 
+ Ensure that `/path/to/INSTALL_FOLDER` exists. Usually this  a directory in your `$PATH`.
+ You may need to use `sudo`.
```
$ DESTDIR="/path/to/INSTALL_DIR" cmake --install build
```
#### Uninstall the App
+ Again in the project root.
+ You must have built and installed the app first...
```
$ cmake --build build --target uninstall
```
+ Of course, if you used `DESTDIR` previously when installing, you will modify the command like so.
```
DESTDIR="/path/to/INSTALL_DIR" cmake --build build --target uninstall
```
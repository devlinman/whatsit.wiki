# Build from Source using `git`

### Requirements
+ Linux
+ Qt >= 6.2
+ qt6-base
+ qt6-webengine
+ CMake
+ C++17 compatible compiler

## Additional Dependencies
- The following packages are needed as the app uses these some of these shared libraries.
- These are Arch package names, available from Arch repos and the AUR. The package names may differ for other distros.
```
  'qt6-base'
  'qt6-webengine'
  'extra-cmake-modules'
  'kwidgetsaddons'
  'kstatusnotifieritem'
  'kiconthemes'
```
### Make deps
```
  'cmake' 
  'git' 
  'vulkan-headers'
```

## Install using CMake
```
git clone https://github.com/devlinman/whatsit
cd whatsit

# Make sure you are in the repository root.
mkdir build
cd build
cmake ..
make -j$(nproc)

# Install the App.
sudo make install
```

+ Optional CMake Flags:
```
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr
```

## Uninstall using CMake
+ You must have built the app and installed it first...

```
cd build
sudo make uninstall
```

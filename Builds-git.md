# Build from Source using `git`

### Requirements
+ Linux
+ Qt >= 6.2
+ qt6-base
+ qt6-webengine
+ CMake
+ C++17 compatible compiler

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

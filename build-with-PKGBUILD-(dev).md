# Build From PKGBUILD

### Make sure this PKGBUILD I provided is correct and valid. I may be incorrect.

+ This is primarily intended for development purposes. Hence the package name will be sufffixed as `dev-build`

+ This PKGBUILD builds from latest commit on github (on master branch).

+ You may customize it to build from a different branch, suiting your purposes.


## PKGBUILD

+ To build using the PKGBUILD file given below, download it, and run:

```
$ makepkg -si
```

```
# Created by devlinman
pkgname=whatsit-dev-build
pkgver=0
pkgrel=1
pkgdesc="whatsit"
arch=('x86_64')
license=('MIT')
depends=(
  'qt6-base'
  'qt6-webengine'
  'kwidgetsaddons'
  'kstatusnotifieritem'
  'kiconthemes'
)
makedepends=(
  'cmake'
  'git'
  'extra-cmake-modules'
  'ninja'
)
source=("git+https://github.com/devlinman/whatsit.git")
sha256sums=('SKIP')

pkgver() {
  cd "$srcdir/$pkgname"
  git describe --tags --long --dirty | sed 's/^v//;s/-/./g'
}


build() {
  cd "$srcdir/$pkgname"

  cmake -B build -S . \
    -GNinja \
    -DCMAKE_BUILD_TYPE=Release

  cmake --build build
}


package() {
  cd "$srcdir/$pkgname"

  DESTDIR="$pkgdir" cmake --install build

}

```


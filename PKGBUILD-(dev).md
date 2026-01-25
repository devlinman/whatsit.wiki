# Build From PKGBUILD

+ This is primarily intended for development purposes. Hence the package name will be sufffixed as `dev-build`

+ This PKGBUILD builds from latest commit on github (on master branch).

+ You may customize it to build from a different branch, suiting your purposes.


## PKGBUILD

+ To build using the PKGBUILD file given below, download it, and run:

`makepkg -si`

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
  'extra-cmake-modules'
  'kwidgetsaddons'
  'kstatusnotifieritem'
  'kiconthemes'
)
makedepends=('cmake' 'vulkan-headers' 'git')
source=("git+https://github.com/devlinman/whatsit.git")
sha256sums=('SKIP')

pkgver() {
  cd "$srcdir/$pkgname"
  git describe --tags --long --dirty | sed 's/^v//;s/-/./g'
}

build() {
  cmake -S "$srcdir/$pkgname" \
        -B "$srcdir/build" \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr

  cmake --build "$srcdir/build"
}

package() {
  DESTDIR="$pkgdir" cmake --install "$srcdir/build"

  # Install licenses if needed. Not needed for dev builds...
  # install -d "$pkgdir/usr/share/licenses/$pkgname"
  # cp -r LICENSES/* "$pkgdir/usr/share/licenses/$pkgname/"

}

```


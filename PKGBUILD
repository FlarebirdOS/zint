pkgname=zint
pkgver=2.15.0
pkgrel=1
pkgdesc="Barcode encoding library supporting over 50 symbologies"
arch=('x86_64')
url="https://zint.org.uk/"
license=(
    'BSD-3-Clause'
    'GPL-3.0-or-later'
)
depends=('libpng')
makedepends=(
    'cmake'
    'ninja'
)
source=(https://downloads.sourceforge.net/zint/${pkgname}-${pkgver}-src.tar.gz)
sha256sums=(bce37d9b86e6127cac63c8b6267ac421116d4ac086519d726eb724f5462d98c7)

build() {
    cd ${pkgname}-${pkgver}-src

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D ZINT_QT6=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}-src

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

pkgname=verdict
pkgver=1.4.4
pkgrel=1
pkgdesc="Compute quality functions of 2 and 3-dimensional regions"
arch=('x86_64')
url="https://github.com/sandialabs/verdict"
license=('BSD-3-Clause')
depends=('glibc')
makedepends=('cmake')
source=(https://github.com/sandialabs/verdict/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(d12d1cd41c6568997df348a72cc2973a662fae1b3634a068ea2201b5f7383186)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D VERDICT_ENABLE_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

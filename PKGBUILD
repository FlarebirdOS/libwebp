pkgname=libwebp
pkgver=1.6.0
pkgrel=1
pkgdesc="WebP library and conversion tools"
arch=('x86_64')
url="https://developers.google.com/speed/webp"
license=('BSD-3-Clause')
depends=(
    'giflib'
    'glibc'
    'libjpeg-turbo'
    'libpng'
    'libtiff'
)
source=(https://storage.googleapis.com/downloads.webmproject.org/releases/webp/${pkgname}-${pkgver}.tar.gz)
sha256sums=(e4ab7009bf0629fd11982d4c2aa83964cf244cffba7347ecd39019a9e38c4564)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-libwebpmux
        --enable-libwebpdemux
        --enable-libwebpdecoder
        --enable-libwebpextras
        --enable-swap-16bit-csp
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

pkgname=findutils
pkgver=4.10.0
pkgrel=1
pkgdesc="GNU utilities to locate files"
arch=('x86_64')
url="https://www.gnu.org/software/findutils/"
license=('GPL-3.0-or-later')
groups=('base' 'base-devel')
depends=('glibc')
makedepends=('python')
options=('!lto')
source=(https://ftp.gnu.org/gnu/${pkgname}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --localstatedir=/var/lib/locate
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

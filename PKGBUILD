pkgname=ocl-icd
pkgver=2.3.4
pkgrel=1
pkgdesc="OpenCL ICD Bindings"
arch=('x86_64')
url="https://github.com/OCL-dev/ocl-icd"
license=('BSD')
depends=('glibc')
makedepends=(
    'ruby'
    'mesa'
    'xmlto'
    'python-asciidoc'
    'opencl-headers>=2.1'
)
source=(https://github.com/OCL-dev/ocl-icd/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(1a302b71b7304cca5a36f69d017b1af2b762cc4c2dd1c0c0e2fc1933db25c9cc)

prepare() {
    cd ${pkgname}-${pkgver}

    autoreconf -fiv
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    # https://wiki.gentoo.org/wiki/Gcc_10_porting_notes/fno_common
    CFLAGS+=' -fcommon'

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

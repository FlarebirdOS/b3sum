pkgname=(
    b3sum
    libblake3
)
pkgbase=b3sum
pkgver=1.8.3
pkgrel=1
pkgdesc="Command line implementation of the BLAKE3 hash function"
arch=('x86_64')
url="https://github.com/BLAKE3-team/BLAKE3"
license=('CC0-1.0 OR Apache-2.0 OR Apache-2.0 WITH LLVM-exception')
depends=('gcc-libs')
makedepends=(
    'cmake'
    'git'
    'onetbb'
    'rust'
)
source=(git+https://github.com/BLAKE3-team/BLAKE3.git#tag=${pkgver})
sha256sums=(70e825e0305e2b37a77957c902b0f617bf8d1b746e42141ebdb2e510bf140b5b)

prepare() {
    cd BLAKE3/b3sum

    cargo fetch --locked --target "$(rustc --print host-tuple)"
}

build() {
    cd BLAKE3

    local cmake_args=(
        -B flarebird-build
        -S c
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D BLAKE3_USE_TBB=1
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build

    (
        cd b3sum
        cargo build --release --locked --offline
    )
}

package_b3sum() {
    cd BLAKE3/b3sum

    install -Dt ${pkgdir}/usr/bin target/release/b3sum
}

package_libblake3() {
    pkgdesc='The official C implementation of BLAKE3'
    depends+=('onetbb')

    cd BLAKE3

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

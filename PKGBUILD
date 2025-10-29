pkgname=libime
pkgver=1.1.12
_lmver=20250113
_dictver=20250327
_tablever=20240108
pkgrel=1
pkgdesc="A library to support generic input method implementation"
arch=('x86_64')
url="https://github.com/fcitx/libime"
license=('LGPL-2.1-or-later')
depends=(
    'boost-libs'
    'fcitx5'
)
makedepends=(
    'boost'
    'cmake'
    'extra-cmake-modules'
    'git'
    'ninja'
    'python'
)
source=(git+ssh://git@github.com/fcitx/libime.git#tag=${pkgver}
    git+ssh://git@github.com/kpu/kenlm.git
    https://download.fcitx-im.org/data/lm_sc.arpa-${_lmver}.tar.zst
    https://download.fcitx-im.org/data/dict-${_dictver}.tar.zst
    https://download.fcitx-im.org/data/table-${_tablever}.tar.zst)
noextract=(lm_sc.arpa-${_lmver}.tar.zst
    dict-${_dictver}.tar.zst
    table-${_tablever}.tar.zst)
sha256sums=(a3c9913711f097de139f67fbe58a912f7166d73128fe76eb1f9e058539d80672
    SKIP
    ee83ecf20d52e8bccdba4cf6cd57183d53c257713a5eb77ee3a63d50fc3796dd
    7ca6be4754c0d4c27ba7702c0dce651659bd2ca1faa5cbf2848d81a0053c8c13
    3e9d87b04a393f131723472c8eaa860dd23c378a3d4f6a9005513b2a95b3614b)

prepare() {
    cd ${pkgname}

    git submodule init
    git config submodule.src/libime/kenlm.url ${srcdir}/kenlm
    git -c protocol.file.allow=always submodule update

    mv ../lm_sc.arpa-${_lmver}.tar.zst data/
    mv ../dict-${_dictver}.tar.zst data/
    mv ../table-${_tablever}.tar.zst data/
    # grep to make sure the version is correct
    grep lm_sc.arpa-${_lmver}.tar.zst data/CMakeLists.txt
    grep dict-${_dictver}.tar.zst data/CMakeLists.txt
    grep table-${_tablever}.tar.zst data/CMakeLists.txt
}

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

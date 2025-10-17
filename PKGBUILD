pkgname=qt6-qttools
pkgver=6.10.0
pkgrel=2
pkgdesc="A cross-platform application and UI framework (Development Tools, QtHelp)"
arch=('x86_64')
url="https://www.qt.io"
license=(
    'GPL-3.0-only'
    'LGPL-3.0-only'
    'LicenseRef-Qt-Commercial'
    'Qt-GPL-exception-1.0'
)
depends=(
    'gcc-libs'
    'glibc'
    'qt6-qtbase'
    'zstd'
)
makedepends=(
    'clang'
    'cmake'
    'git'
    'litehtml'
    'llvm'
    'ninja'
    'qt6-qtdeclarative'
    'vulkan-headers'
)
source=(git+https://code.qt.io/qt/${pkgname#*-}#tag=v${pkgver}
    git+https://code.qt.io/playground/qlitehtml)
sha256sums=(b800f879b6dec5099e266bf7366bc736dc67e67e6727daf5a98725980b9aab06
    SKIP)

prepare() {
    cd ${pkgname#*-}

    git submodule init
    git submodule set-url src/assistant/qlitehtml ${srcdir}/qlitehtml
    git -c protocol.file.allow=always submodule update
}

build() {
    cd ${pkgname#*-}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D INSTALL_LIBDIR=lib64
        -D QT_INSTALL_XDG_DESKTOP_ENTRIES=ON
        -D QLITEHTML_USE_SYSTEM_LITEHTML=ON
        -D CMAKE_MESSAGE_LOG_LEVEL=STATUS
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname#*-}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    install -vdm755 ${pkgdir}/usr/bin
    for i in $(ls ${pkgdir}/usr/lib64/qt6/bin); do
        ln -s /usr/lib64/qt6/bin/${i} ${pkgdir}/usr/bin/${i}
    done
}

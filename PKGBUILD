pkgname=kinfocenter
pkgver=6.5.0
pkgrel=1
pkgdesc="A utility that provides information about a computer system"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'aha'
    'bash'
    'clinfo'
    'dmidecode'
    'gcc-libs'
    'glibc'
    'glu'
    'iproute2'
    'kauth'
    'kcmutils'
    'kconfig'
    'kcoreaddons'
    'kdeclarative'
    'ki18n'
    'kio'
    'kirigami'
    'kservice'
    'libdisplay-info'
    'libdrm'
    'libpulse'
    'libusb'
    'lm-sensors'
    'mesa-utils'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'solid'
    'systemd-libs'
    'systemsettings'
    'vulkan-tools'
    'wayland-utils'
    'xorg-xdpyinfo'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'fwupd'
    'kdoctools'
    'vulkan-headers'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(dc3cbda3ad1a65ac7ebdb02f6937abd5467d33d4938d60c33b5b4878fe38d83b)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D CMAKE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

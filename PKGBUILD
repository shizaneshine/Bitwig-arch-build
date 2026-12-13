pkgname=bitwig-studio
pkgver=6.1
pkgrel=1
pkgdesc="Music production and performance system"
arch=('x86_64')
url="https://bitwig.com"
license=('custom')
depends=(
  'glibc' 'gcc-libs' 'zlib' 'expat'
  'libx11' 'libxau' 'libxdmcp' 'libxrender' 'libxcursor' 'libxfixes'
  'fontconfig' 'freetype2' 'pixman' 'cairo'
  'libxcb' 'xcb-util' 'xcb-util-wm' 'xcb-imdkit'
  'libxkbcommon' 'libxkbcommon-x11'
  'alsa-lib' 'pipewire-jack' 'xdg-utils'
  'lib32-gcc-libs' 'lib32-zlib'
  'lib32-libx11' 'lib32-libxau' 'lib32-libxdmcp' 'lib32-libxrender'
  'lib32-fontconfig' 'lib32-pixman' 'lib32-cairo'
  'lib32-libxcb' 'lib32-libxkbcommon' 'lib32-libxkbcommon-x11'
)
optdepends=(
  'ffmpeg: поддержка MP3 и видео'
  'libbsd: дополнительная совместимость библиотек'
)
provides=('clap-host' 'vst-host' 'vst3-host')
conflicts=('bitwig-studio-legacy' 'bitwig-8-track')
options=('!strip')
source=("bitwig-studio-6.1.deb")
noextract=("bitwig-studio-6.1.deb")
sha256sums=('SKIP')

package() {
  bsdtar -O -xf "${srcdir}/bitwig-studio-6.1.deb" data.tar.* | bsdtar -C "${pkgdir}" -xf -
}

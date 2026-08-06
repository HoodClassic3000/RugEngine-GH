# Maintainer: Rug Engine <noreply@users.noreply.github.com>
pkgname=rug-engine-bin
_pkgname=rug-engine
pkgver=2.0.1
pkgrel=1
pkgdesc="Desktop client for Rugplay with a scriptable Lua trading engine"
arch=('x86_64')
url="https://github.com/HoodClassic3000/RugEngine-GH"
license=('LicenseRef-RugEngine')
depends=('webkit2gtk-4.1' 'gtk3' 'librsvg' 'libappindicator-gtk3' 'openssl')
optdepends=('libnotify: desktop notifications for alerts')
provides=("$_pkgname")
conflicts=("$_pkgname")
options=('!strip' '!debug')
source=("$_pkgname-$pkgver.deb::$url/releases/download/v$pkgver/rug-engine_${pkgver}_amd64.deb"
        "$_pkgname-$pkgver.LICENSE::$url/releases/download/v$pkgver/LICENSE")
sha256sums=('d6663f04d5f4af2a01c56177a03c2a6fbd78238ee71b8a51e2dfe8ad0db9515b'
            '0bc39fd9886dcb0f6d4a62be1ea239fabf251fa906d8407f44b0d13452f6a1bc')

package() {
  # The upstream build is a Debian package. Unpack its payload straight into
  # $pkgdir; the layout (usr/bin, usr/share/applications, usr/share/icons)
  # already matches what Arch expects.
  bsdtar -xf "$srcdir/$_pkgname-$pkgver.deb" -C "$srcdir" data.tar.gz
  bsdtar -xf "$srcdir/data.tar.gz" -C "$pkgdir"

  # Upstream names the binary rugplay-app. Expose it under the product name too
  # so `rug-engine` works from a terminal.
  ln -s /usr/bin/rugplay-app "$pkgdir/usr/bin/$_pkgname"

  install -Dm644 "$srcdir/$_pkgname-$pkgver.LICENSE" \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}

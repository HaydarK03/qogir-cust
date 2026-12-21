
# Maintainer: Radova Core Team

# Upstream
_upstream=Qogir-icon-theme
_upstream_version=2025-02-15

# Package
pkgname=radova-qogir
pkgver=${_upstream_version//-/.}
pkgrel=1

pkgdesc="Qogir icon theme with Radova desktop integration"
arch=('any')
url="https://github.com/vinceliuice/Qogir-icon-theme"
license=('GPL-3.0-or-later')

depends=(
    'hicolor-icon-theme'
)

makedepends=(
    'gtk-update-icon-cache'
)

options=('!strip')

source=(
    "$pkgname-$pkgver.tar.gz::https://github.com/vinceliuice/$_upstream/archive/$_upstream_version.tar.gz"
)

sha256sums=(
    'b0d07cad5601e0341a53a62df0ed111823b75fc38741d435486620a59fb239ee'
)

backup=(
    'etc/gtk-3.0/settings.ini'
)

package() {
    cd "$_upstream-$_upstream_version"

    # Install Qogir icon themes
    install -d "$pkgdir/usr/share/icons"
    ./install.sh -d "$pkgdir/usr/share/icons"

    # Install GTK 3 configuration
    install -Dm644 \
        "$startdir/config/gtk-3.0/settings.ini" \
        "$pkgdir/etc/gtk-3.0/settings.ini"

    # Install GTK 4 configuration template
    install -Dm644 \
        "$startdir/config/gtk-4.0/settings.ini" \
        "$pkgdir/usr/share/radova-qogir/config/gtk-4.0/settings.ini"

    # Generate icon cache
    for theme in "$pkgdir"/usr/share/icons/*; do
        if [[ -f "$theme/index.theme" ]]; then
            gtk-update-icon-cache -q -t "$theme"
        fi
    done
}

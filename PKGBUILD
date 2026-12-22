
# Maintainer: Muhammad Haydar Ilham Kamil <kamil@radova.org>

_pkgname="Qogir-icon-theme"
_pkgver="2025-02-15"

pkgname="qogir"
pkgver="${_pkgver//-/.}"
pkgrel=1

pkgdesc="Qogir icon theme for Radova Linux"
arch=('any')
url="https://github.com/vinceliuice/Qogir-icon-theme"
license=('GPL-3.0-or-later')

depends=('gtk-update-icon-cache' 'gsettings-desktop-schemas')

source=(
    "$pkgname-$pkgver.tar.gz::https://github.com/vinceliuice/$_pkgname/archive/$_pkgver.tar.gz"
)

sha256sums=(
    'b0d07cad5601e0341a53a62df0ed111823b75fc38741d435486620a59fb239ee'
)

validpgpkeys=('7581E1F575145315252F2351A256F49F490C30E1') # haydar private key

options=('!strip')

package() {
    cd "$srcdir/$_pkgname-$_pkgver"

    install -d "$pkgdir/usr/share/icons"

    ./install.sh -d "$pkgdir/usr/share/icons"

    # Refresh installed icon theme caches
    for theme in "$pkgdir"/usr/share/icons/*; do
        if [[ -f "$theme/index.theme" ]]; then
            gtk-update-icon-cache -q -t "$theme" || true
        fi
    done

    install -d "$pkgdir/usr/share/glib-2.0/schemas"
    cat > "$pkgdir/usr/share/glib-2.0/schemas/90_radova-qogir.gschema.override" <<'EOF'
[org.gnome.desktop.interface]
icon-theme='Qogir'
EOF
}

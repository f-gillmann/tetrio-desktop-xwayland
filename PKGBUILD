pkgname=tetrio-desktop-xwayland
pkgver=11.0.0
pkgrel=1
pkgdesc='TETR.IO desktop client'
arch=('x86_64')
license=('custom')
url='https://tetr.io/'
depends=('libxss')
source=("$pkgname-$pkgver.deb::https://tetr.io/about/desktop/builds/${pkgver%.*.*}/TETR.IO%20Setup.deb"
        LICENSE) # https://tetr.io/about/terms/
sha256sums=('30d09f2e6ae122e906257554206272b0b45097aa2d822c5c8dbf51a8eda37d14'
            '1f40e9fd863da2793c4b9cd96f8a74fc89ac3cee0ebd1847aa11408c27891d38')

package() {
    cd "$srcdir"

    bsdtar -xf data.tar.xz -C "$pkgdir"

    # Patch desktop file Exec line to force XWayland.
    # ELECTRON_OZONE_PLATFORM_HINT=auto (set by some Wayland compositors) causes native Wayland
    # which fails on NVIDIA due to GBM modifier mismatch (ReadPixels stall, no window).
    # XWayland uses GLX — fully hardware-accelerated on NVIDIA with no flickering
    # thanks to explicit sync support (NVIDIA 555+, xorg-xwayland 24.1+).
    sed -i "s|Exec=/opt/TETR.IO/TETR.IO %U|Exec=/opt/TETR.IO/TETR.IO --ozone-platform=x11 %U|" \
        "$pkgdir/usr/share/applications/TETR.IO.desktop"

    # Wrapper script so CLI launches also get the flag
    mkdir -p "$pkgdir/usr/bin"
    cat > "$pkgdir/usr/bin/$pkgname" << 'EOF'
#!/bin/sh
exec /opt/TETR.IO/TETR.IO --ozone-platform=x11 "$@"
EOF
    chmod 755 "$pkgdir/usr/bin/$pkgname"

    install -Dm 644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"

    chmod -R go-w "$pkgdir"
}


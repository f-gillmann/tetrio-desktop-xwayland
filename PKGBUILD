pkgname=tetrio-desktop-xwayland
pkgver=10.0.0
pkgrel=1
pkgdesc='TETR.IO desktop client'
arch=('x86_64')
license=('custom')
url='https://tetr.io/'
depends=('libxss')
source=("$pkgname-$pkgver.deb::https://tetr.io/about/desktop/builds/${pkgver%.*.*}/TETR.IO%20Setup.deb"
        LICENSE) # https://tetr.io/about/terms/
sha256sums=('e3635a6f8d479bbf8dc56fdee7a65b2cf652e9633ef6e1acfc6c6f7055b4abdf'
            '28560c022b9bf2efde3a947620e470971bae8b00276289bffd7de3d6a77dd471')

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


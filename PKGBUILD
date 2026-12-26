# Maintainer: SIBDuck <sibduck.dev@gmail.com>
pkgname=linux-achievements
pkgver=1.0.0
pkgrel=1
pkgdesc="The utility adding achievements into your GNU/Linux system!"
arch=('any')
url="https://github.com/SIBDuck/linux-achievements"
license=('AGPL-3.0-or-later')
depends=('python' 'python-watchdog' 'python-psutil')
makedepends=('python-build' 'python-installer' 'python-wheel' 'python-setuptools')
source=("${pkgname}-${pkgver}.tar.gz::${url}/archive/refs/tags/v${pkgver}.tar.gz")
sha256sums=('77c8c7bfc0414f32e212409a6ef77f4691d2f66924c8aeba8dbb09df61e662ab')
build(){
    cd "${srcdir}/${pkgname}-${pkgver}"
    python -m build --wheel --no-isolation
}
package() {
    cd "${srcdir}/linux-achievements-${pkgver}"
    python -m installer --destdir="${pkgdir}" dist/*.whl
    install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
    install -Dm644 assets/services/lad.service "${pkgdir}/usr/lib/systemd/user/lad.service"
    install -Dm755 assets/services/lad.run "${pkgdir}/usr/share/linux-achievements/runit/lad/run"
}



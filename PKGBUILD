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
sha256sums=('a7b3bcf5cc58f8a92821982e97893f5fe1c04568acb084618b392874d68c3662')
build(){
    cd "${srcdir}/${pkgname}-${pkgver}"
    python -m build --wheel --no-isolation
}
package() {
    cd "${srcdir}/Linux-Achievements-${pkgver}"
    python -m installer --destdir="${pkgdir}" dist/*.whl
    install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
    install -Dm644 assets/services/lad.service "${pkgdir}/usr/lib/systemd/user/lad.service"
    install -Dm755 assets/services/lad.run "${pkgdir}/usr/share/linux-achievements/runit/lad/run"
}



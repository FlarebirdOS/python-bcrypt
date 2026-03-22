pkgname=python-bcrypt
pkgver=5.0.0
pkgrel=1
pkgdesc="Modern password hashing for your software and your servers"
arch=('x86_64')
url="https://github.com/pyca/bcrypt"
license=('Apache-2.0')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools-rust'
    'python-wheel'
)
source=(https://github.com/pyca/bcrypt/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(00426239c15a99c6b3f61a43d5c825fb53ee64921ceb0bdf95d22d581bdba67e)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}

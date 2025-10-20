# Maintainer: Dwi Mulia Mokoginta <dwi-mulia-mokoginta@protonmail.com>
# Contributor: chendaniely <chendaniely@gmail.com>
# Contributor: Conor Anderson <conor@conr.ca>
# Contributor: Dan Denkijin < dandenkijin at gmail dot com >
_ensure_node_version() {
  export NVM_DIR="${srcdir}/.nvm"
  source /usr/share/nvm/init-nvm.sh
  nvm install 18
  nvm use 18
}

pkgname=nteract
pkgver=0.28.0
pkgrel=4
pkgdesc="Interactive literate coding notebook"
url="https://nteract.io/"
arch=("x86_64")
license=("BSD")

depends=("gtk3" "nss" "libxcrypt" "libxcrypt-compat" "ruby" "python")
makedepends=("nodejs" "nvm" "npm" "yarn" "uv")
optdepends=("ihaskell: support for Haskell"
            "sagemath-jupyter: support for SageMath"
            "python-ipykernel: support for Python 3"
            "julia: support for Julia (requires the \"IJulia\" package)"
            "r: support for R (requires the \"IRkernel\" package)")

conflicts=("nteract-bin" "nteract-appimage")
replaces=("${pkgname}")
provides=("${pkgname}")

source=("${pkgname}-v${pkgver}.tar.gz::https://github.com/nteract/nteract/archive/refs/tags/v${pkgver}.tar.gz"
        "LICENSE::https://raw.githubusercontent.com/nteract/nteract/main/LICENSE"
        "${pkgname}.desktop")

sha256sums=('5132a05ca269aa3b1b0a96cbe4a7b9956454069029173f6f1cb3d73a59a83073'
            '866e6fa48cb8810d36d8d85a3085d7aa1c4317d3731f0ef84919428fee87bf71'
            'cbe2839d6ce4e7fdcf2936a57ca025618dc2bebc42106e80482a300733abf2d7')

install="${pkgname}.install"

prepare() {
  cd "${srcdir}"
  patch --forward --strip=1 < ../package.patch 
}

build() {
  cd "${srcdir}/${pkgname}-${pkgver}"
  # Ensure our node version for building zeromq 
  unset npm_config_prefix
  _ensure_node_version
  # Ensure Python version for nteract
  uv python install 3.10
  export NODE_OPTIONS="--max-old-space-size=8192 --openssl-legacy-provider"
  uv run --python 3.10 yarn
  uv run --python 3.10 yarn verifyBeforePublish
  uv run --python 3.10 yarn dist
}

package() {
  install -Dm 644 "LICENSE" 		"${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm 644 "${pkgname}.desktop"	"${pkgdir}/usr/share/applications/${pkgname}.desktop"
  install -Dm 644 "${srcdir}/${pkgname}-${pkgver}/applications/desktop/static/icon.png"		"${pkgdir}/usr/share/pixmaps/${pkgname}.png"
  mkdir -p "${pkgdir}/opt"
  cp -ar "${srcdir}/${pkgname}-${pkgver}/applications/desktop/dist/linux-unpacked/${pkgname}"	"${pkgdir}/opt/${pkgname}"
}

# Maintainer: Eren Eksen <https://github.com/ErenEksen>
pkgname=yazi-agent-git
pkgver=r1915.b755b56
pkgrel=1
pkgdesc="Opinionated LLM agent that rewrites standards"
arch=('x86_64' 'aarch64')
url="https://src.krea.to/kreato/yazi"
license=('GPL-3.0-only')
makedepends=('git' 'go')
source=("$pkgname::git+https://src.krea.to/kreato/yazi.git")
sha256sums=('SKIP')

pkgver() {
  cd "$pkgname"
  printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
}

build() {
  cd "$pkgname"
  export CGO_ENABLED=0 GOFLAGS="-buildvcs=false -trimpath -mod=readonly -modcacherw"
  go build -ldflags "-X src.krea.to/kreato/yazi/internal/buildinfo.Version=$pkgver" \
    -o build/ ./cmd/yazi ./cmd/yazi-runtime
}

package() {
  cd "$pkgname"
  install -Dm755 build/yazi "$pkgdir/usr/bin/yazi-agent"
  install -Dm755 build/yazi-runtime -t "$pkgdir/usr/bin/"
}

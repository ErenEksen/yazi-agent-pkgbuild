# Maintainer: Eren Eksen <https://github.com/ErenEksen>
pkgname=yazi-agent-git
pkgver=r1915.b755b56
pkgrel=2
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

prepare() {
  cd "$pkgname"
  # The yazi file manager owns ~/.config/yazi and ~/.local/state/yazi; move ours to yazi-agent.
  local f dirs=(internal/config/{config,context_dirs}.go internal/app/{plugin_config,service_new}.go
    internal/endpoints/store.go internal/secretpaths/secretpaths.go internal/tui2/theme/theme.go
    cmd/yazi-runtime/interactive.go)
  sed -i -E '/filepath\.Join\(/s/, "yazi"([,)])/, "yazi-agent"\1/g' "${dirs[@]}"
  for f in "${dirs[@]}"; do grep -q '"yazi-agent"' "$f" || { echo "path patch no longer matches $f" >&2; return 1; }; done
  # Fail instead of silently sharing the file manager's directories if upstream adds a new path.
  if grep -rnE --include='*.go' --exclude='*_test.go' 'Join\([^)]*"yazi"[,)]' cmd internal |
    grep -vE '^(cmd/yazi-runtime/(main|managed_update)|internal/(buildinfo/changelog|release/release|sshtunnel/bootstrap))\.go:'; then
    echo "unpatched yazi directory above; update prepare()" >&2; return 1
  fi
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

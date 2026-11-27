Arch Linux PKGBUILD for [Yazi](https://src.krea.to/kreato/yazi), Kreato's LLM agent.

```bash
git clone https://github.com/ErenEksen/yazi-agent-pkgbuild.git
cd yazi-agent-pkgbuild
makepkg -si
```

The command is installed as `yazi-agent`, so it does not clash with the file manager.

## Automatic updates with paru

Add this to `~/.config/paru/paru.conf` (create the file if it does not exist):

```ini
Include = /etc/paru.conf

[yazi-agent]
Url = https://github.com/ErenEksen/yazi-agent-pkgbuild
```

```bash
paru -Sy --pkgbuilds     # review and accept the PKGBUILD
paru -S yazi-agent-git
```

After that, `paru -Syu` updates the package in two cases:

- **Upstream has new commits:** paru compares the latest commit of the Yazi repo with the installed one and rebuilds (needs `Devel` in paru.conf).
- **This PKGBUILD changes:** only when `pkgver` or `pkgrel` is bumped here.

Arch Linux PKGBUILD for [Yazi](https://src.krea.to/kreato/yazi), Kreato's LLM agent.

```bash
git clone https://github.com/ErenEksen/yazi-agent-pkgbuild.git
cd yazi-agent-pkgbuild
makepkg -si
```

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

After that, `paru -Syu` updates the packages.

## Differences from upstream

So it can be installed next to the yazi file manager, this package renames the command to `yazi-agent` and keeps its files in `~/.config/yazi-agent` and `~/.local/state/yazi-agent` instead of `~/.config/yazi` and `~/.local/state/yazi`.

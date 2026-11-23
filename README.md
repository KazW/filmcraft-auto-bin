# filmcraft-auto-bin

AUR package that installs [FilmCraft](https://github.com/storytold/filmcraft),
an open-source non-linear video editor written in Rust, from the official
upstream binary release tarball.

## What's included

The prebuilt Linux release (`filmcraft-<version>-linux-<arch>.tar.gz`), for
both `x86_64` and `aarch64`:

- **Binaries:** `/usr/bin/filmcraft` (the editor) and `/usr/bin/filmcraft-cli`
- **Desktop integration:** `.desktop` entry, hicolor icons, AppStream metadata,
  and the `application/x-filmcraft` MIME type, installed to the usual
  `/usr/share` locations
- **Licenses:** upstream's MIT/Apache-2.0 license texts plus the OFL notices for
  the bundled fonts

## Install

```bash
yay -S filmcraft-auto-bin
```

Or manually:

```bash
git clone https://aur.archlinux.org/filmcraft-auto-bin.git
cd filmcraft-auto-bin
makepkg -si
```

## Automatic updates

A GitHub Actions workflow checks every 3 hours for new FilmCraft releases and pushes
updates to the AUR automatically.

## License

The packaging files in this repository are provided under
[Apache-2.0](LICENSE.md). FilmCraft itself is dual-licensed under MIT and
Apache-2.0 by the [upstream project](https://github.com/storytold/filmcraft).

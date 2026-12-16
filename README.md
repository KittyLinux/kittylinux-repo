# kittylinux-repo

This repository hosts the **KittyLinux package repository**: the signed pacman packages of
[KittyLinux](https://github.com/KittyLinux/kittylinux). It holds no source code. The packages are built
from [`packages/`](https://github.com/KittyLinux/kittylinux/tree/main/packages) in the main repository.

## Where the packages are

In the release **[`kittylinux`](https://github.com/KittyLinux/kittylinux-repo/releases/tag/kittylinux)**.
It's a rolling release: the files are replaced whenever a package gets a new version. pacman reads it
through `kittylinux-mirrorlist`:

```ini
[kittylinux]
Include = /etc/pacman.d/kittylinux-mirrorlist
```

```ini
# /etc/pacman.d/kittylinux-mirrorlist
Server = https://github.com/KittyLinux/kittylinux-repo/releases/download/$repo
```

New installs set this up for you. For installs from older ISOs, see
[Using the KittyLinux repository](https://kittylinux.github.io/kittylinux/docs-repository.html).

## Signatures

Every package, and the database (`kittylinux.db`), is signed with the KittyLinux package signing key.
pacman checks the signatures and refuses anything that doesn't match. The key comes with the
`kittylinux-keyring` package, and its fingerprint is published in the
[docs](https://kittylinux.github.io/kittylinux/docs-repository.html).

## How publishing works

[`.github/workflows/publish.yml`](.github/workflows/publish.yml) runs every hour and on demand:

1. It checks out the main repository and works out which package files the current source makes
   (`ci/expected-packages.sh`). If they're all published already, it stops.
2. It builds every package in a fresh Arch Linux container (`ci/build-packages.sh`), including the
   name check.
3. It signs the packages and the database (`ci/sign-repo.sh`), refusing unless the signing key is the
   one in `kittylinux-keyring`, and checks every signature.
4. It uploads the packages first and the database last, so pacman never sees a database that lists
   files that aren't there yet. Then it removes superseded package files.

The signing key is stored as the repository secrets `KITTY_SIGNING_KEY` and
`KITTY_SIGNING_PASSPHRASE`. See [docs/signing.md](https://github.com/KittyLinux/kittylinux/blob/main/docs/signing.md).

## License

The packages are licensed as their contents say (mostly GPL-3.0-or-later). The build scripts live in the
main repository, under GPL-3.0-or-later.

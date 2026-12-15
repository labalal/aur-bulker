# aur-bulker — AUR packaging for Bulker

AUR **source** PKGBUILD for [Bulker](https://github.com/labalal/Bulker)
(`bulker-rs` binary), v1.0.0. This GitHub repo is the canonical
packaging source; `aur.archlinux.org/bulker` is the publish target.
It is not published yet because AUR new-account registration is
**temporarily paused (HTTP 503)** while Arch deals with a wave of
automated/malicious account creation — there is no manual queue.
Reopening will be announced on aur-general / the Arch news feed.
Everything else (SSH key pinned, `.SRCINFO` generated) is ready to
push within minutes once registration reopens.

## Install (Arch-based distros)

```bash
# Once published to the AUR:
yay -S bulker        # or: paru -S bulker

# From this repo (works today, no AUR account needed):
git clone https://github.com/labalal/aur-bulker.git
cd aur-bulker
makepkg -si
```

Runtime deps (`ffmpeg`, `aria2`, `yt-dlp`, `android-tools`) are pulled
automatically. Apple Music support additionally needs gamdl:
`uv tool install "gamdl[widevine]"` (see guide in the main repo,
`docs/USER_GUIDE.md`). After installing, run `bulker-rs doctor`.

## Maintainer: publish/update on the AUR

```bash
# one-time (once AUR registration reopens): create an account at
# aur.archlinux.org and register an SSH public key
# (e.g. ~/.ssh/id_ed25519.pub) in its settings, then:
git clone git@github.com:labalal/aur-bulker.git && cd aur-bulker
makepkg --printsrcinfo > .SRCINFO
git remote add aur ssh://aur@aur.archlinux.org/bulker.git
git push aur HEAD:master            # first push creates the AUR package

# per release: bump pkgver + sha256sums (source tarball of the new
# tag), regenerate .SRCINFO, commit + push here and to aur.
```

## Build note (why `build()` strips `-flto`)

If the builder's `makepkg.conf` enables `-flto=auto` in
`CFLAGS`/`LDFLAGS`, the `cc` crate compiles Bulker's bundled
sqlite3/mimalloc C code to slim GCC-LTO bytecode that the final
rustc link cannot read (`undefined symbol: mi_* / sqlite3_*`).
`build()` strips `-flto` tokens from the flags; Rust-side LTO from
`Cargo.toml` is unaffected. Verified with a full `makepkg` build
(`bulker-1.0.0-1-x86_64.pkg.tar.zst`) on Arch.

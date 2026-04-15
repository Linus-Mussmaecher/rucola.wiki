The many different ways to install `rucola`.
The program is provided for Linux, Windows and MacOS.
Installation from the AUR is only possible on Linux, but all other methods are platform independent.

### Installation Scripts & Tarballs
For installation instructions via shell script, `.msi`, homebrew or tarball, see the [latest release](https://github.com/Linus-Mussmaecher/rucola/releases).
These installers are generated using [`cargo dist`](https://github.com/axodotdev/cargo-dist) and are provided for Windows, Mac and Linux.

### Packages

<a href="https://repology.org/project/rucola/versions">
    <img src="https://repology.org/badge/vertical-allrepos/rucola.svg" alt="Packaging status" align="right">
</a>

Install `rucola` from the [official Arch User Repositories](https://archlinux.org/packages/extra/x86_64/rucola/) using [pacman](https://wiki.archlinux.org/title/pacman):

```
pacman -S rucola
```

Install from [`TUR`](https://github.com/termux-user-repository/tur) using `pkg` to use `rucola` on Android devices:

```
  # First enable the TUR repo in Termux
  pkg install tur-repo
  pkg install rucola
 ```

Install for [NetBSD](https://www.netbsd.org/) using `pkgin`:

```
 pkgin install rucola
```

Install on [NixOS](https://nixos.org/):

```
 nix profile install github:Linus-Mussmaecher/rucola
```

Or run `rucola` directly without installing it:

```
 nix run github:Linus-Mussmaecher/rucola
```

Rucola is also packaged for some other distributions as seen on the right.

### Crates.io
Install using `cargo` from [`crates.io`](https://crates.io/crates/rucola-notes):
```
 cargo install --locked rucola-notes
```

### Manual Build
If you want to build the latest commit of rucola by yourself, you can clone the repository, build & install: 
```
 git clone https://github.com/Linus-Mussmaecher/rucola
 cd rucola
 cargo install --locked --path .
```

### Pre-Built Binaries
#### Install prebuilt binaries via shell script

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/Linus-Mussmaecher/rucola/releases/download/v0.7.0/rucola-notes-installer.sh | sh
```

#### Install prebuilt binaries via powershell script

```sh
powershell -ExecutionPolicy Bypass -c "irm https://github.com/Linus-Mussmaecher/rucola/releases/download/v0.7.0/rucola-notes-installer.ps1 | iex"
```

#### Install prebuilt binaries via Homebrew

```sh
brew install Linus-Mussmaecher/tap/rucola
```

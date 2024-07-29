The many different ways to install `rucola`.
The program is provided for Linux, Windows and MacOS.
Installation from the AUR is only possible on Linux, but all other methods are platform independent.

Note that in any case, some sort of [Nerd font](https://www.nerdfonts.com) will be required to properly display some of the icons.

### Installation Scripts & Tarballs
For installation instructions via shell script, `.msi`, homebrew or tarball, see the [latest release](https://github.com/Linus-Mussmaecher/rucola/releases).
These installers are generated using [`cargo dist`](https://github.com/axodotdev/cargo-dist) and are provided for Windows, Mac and Linux.

### AUR
Install `rucola` from the Arch User Repository either by building from source:
```
 pacman -S rucola-notes
```
or by installing a prepackaged binary:
```
 pacman -S rucola-notes-bin
```
Or install with an AUR helper such as `yay` as pick your install method:
```
 yay rucola
```
### Crates.io
Install using `cargo` from [`crates.io`](https://crates.io/crates/rucola-notes):
```
 cargo install rucola-notes
```

### Manual Build
If you want to build the latest commit of rucola by yourself, you can clone the repository, build & install: 
```
 git clone https://github.com/Linus-Mussmaecher/rucola
 cd rucola
 cargo install --path .

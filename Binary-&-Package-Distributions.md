## Linux

[![Packaging status](https://repology.org/badge/vertical-allrepos/trojan.svg)](https://repology.org/metapackage/trojan)

### Ubuntu 16.04-18.10 (excluding 17.04)

```bash
sudo add-apt-repository ppa:greaterfire/trojan
sudo apt-get update
sudo apt-get install trojan
```

### Arch Linux

```bash
sudo pacman -S trojan
```

### Gentoo Linux

Install `layman` and add `trojan-gentoo` overlay:
```
emerge -av layman
layman -S
layman -a trojan-gentoo
```
And then install it:
```
emerge -av trojan
```

### AOSC OS

You need to enable testing repo and run
```bash
sudo apt-get install trojan
```

## macOS & Windows (>=Vista)

https://github.com/trojan-gfw/trojan/releases/latest

### macOS Install Script

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/trojan-gfw/trojan-macos-install/master/install.sh)"
```

### Brew tap

```bash
brew install trojan-gfw/trojan/trojan
```
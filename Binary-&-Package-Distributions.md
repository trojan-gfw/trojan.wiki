## Linux

[![Packaging status](https://repology.org/badge/vertical-allrepos/trojan.svg)](https://repology.org/metapackage/trojan)

### Ubuntu 16.04, 18.04, 18.10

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
sudo emerge -av layman
sudo layman -S
sudo layman -a trojan-gentoo
```
And then install it:
```
sudo emerge -av trojan
```

### AOSC OS

You need to enable testing repo and run
```bash
sudo apt-get install trojan
```

### Fedora

```
sudo dnf copr enable fei1yang/trojan 
sudo dnf in trojan
```

## macOS & Windows (>=Vista)

https://github.com/trojan-gfw/trojan/releases/latest
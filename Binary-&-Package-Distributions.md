## Linux

[![Packaging status](https://repology.org/badge/vertical-allrepos/trojan.svg)](https://repology.org/metapackage/trojan)

### AOSC OS

```bash
sudo apt-get install trojan
```

### Arch Linux

```bash
sudo pacman -S trojan
```

#### AUR

```bash
$(AURHelper) -S trojan-git
```

### Fedora

```bash
sudo dnf copr enable fei1yang/trojan 
sudo dnf in trojan
```

### Gentoo

Install `layman` and add `trojan-gentoo` overlay:

```bash
sudo emerge -av layman
sudo layman -S
sudo layman -a trojan-gentoo
```

and then install it:

```bash
sudo emerge -av trojan
```

### Ubuntu (>=18.04)

```bash
sudo add-apt-repository ppa:greaterfire/trojan
sudo apt-get update
sudo apt-get install trojan
```

## macOS & Windows (>=Vista)

https://github.com/trojan-gfw/trojan/releases/latest
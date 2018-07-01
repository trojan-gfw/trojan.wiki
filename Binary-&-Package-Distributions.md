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

Open `/etc/portage/repos.conf/layman.conf` and add
```
[trojan-gentoo]
priority = 50
location = /var/lib/layman/trojan-gentoo
sync-type = git
sync-uri = https://github.com/trojan-gfw/trojan-gentoo
auto-sync = Yes
```
then sync and install
```bash
sudo emerge --sync
sudo emerge -av net-proxy/trojan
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
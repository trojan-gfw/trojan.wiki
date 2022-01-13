## Linux

[![Packaging status](https://repology.org/badge/vertical-allrepos/trojan.svg)](https://repology.org/metapackage/trojan)

### Quickstart Script

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/trojan-gfw/trojan-quickstart/master/trojan-quickstart.sh)"
```

or

```bash
sudo bash -c "$(wget -O- https://raw.githubusercontent.com/trojan-gfw/trojan-quickstart/master/trojan-quickstart.sh)"
```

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

### Debian

#### 10

```bash
sudo apt install trojan
```

#### <= 9

```bash
TROJAN_DEBIAN_VERSION="1.10.0-3"

sudo apt update
sudo apt install build-essential devscripts debhelper cmake libboost-system-dev libboost-program-options-dev libssl-dev default-libmysqlclient-dev python3 curl openssl
dget http://ftp.us.debian.org/debian/pool/main/t/trojan/trojan_${TROJAN_DEBIAN_VERSION}.dsc
dpkg-source -x trojan_${TROJAN_DEBIAN_VERSION}.dsc trojan-${TROJAN_DEBIAN_VERSION}
cd trojan-${TROJAN_DEBIAN_VERSION}/
dpkg-buildpackage -us -uc -d
sudo dpkg -i ../trojan_${TROJAN_DEBIAN_VERSION}_$(dpkg-architecture -q DEB_BUILD_ARCH).deb
sudo apt purge devscripts debhelper cmake # you can remove it now
```

### EPEL 8 (RHEL 8 or CentOS 8)

#### Enable EPEL repository

If you have enabled this before, just ignore this step and go ahead.
[Tutorial for enabling EPEL repository](https://fedoraproject.org/wiki/EPEL).

```
dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
## for CentOS 8
dnf config-manager --set-enabled PowerTools
## for RHEL 8
ARCH=$( /bin/arch )
subscription-manager repos --enable "codeready-builder-for-rhel-8-${ARCH}-rpms"
```

#### Install trojan from EPEL

```bash
sudo dnf install trojan
```

### Fedora

```bash
sudo dnf install trojan
```

### Gentoo

```bash
sudo emerge --sync
sudo emerge -av trojan
```

### Ubuntu

**Not for Debian**

#### 18.10 & 19.04

```bash
sudo add-apt-repository ppa:greaterfire/trojan
sudo apt-get update
sudo apt-get install trojan
```

#### >= 19.04

```bash
sudo apt-get install trojan
```

### Pre-compiled binary

https://github.com/trojan-gfw/trojan/releases/latest

## Chrome OS

There are two ways:

1. Use [crouton](https://github.com/dnschneid/crouton) to install a linux chroot environment, and install trojan just like in a normal linux.
2. Enable Google's `Linux (beta)` in the settings, and run the following commands in the terminal:

   ```bash
   sudo -i
   apt update
   apt -y install git g++ cmake libboost-system-dev libboost-program-options-dev libssl-dev default-libmysqlclient-dev
   git clone https://github.com/trojan-gfw/trojan.git
   cd trojan/
   cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr -DSYSTEMD_SERVICE=ON .
   make install
   ```

   or you can upgrade it to Debian Buster:

   ```bash
   sudo -i
   apt update && apt dist-upgrade
   cp /etc/apt/sources.list /etc/apt/sources.list.bak
   sed -i 's/stretch/buster/g' /etc/apt/sources.list
   apt update && apt dist-upgrade
   apt install trojan
   ```

**Note: The IP address of the SOCKS5 proxy is not `127.0.0.1`, check it by running `ifconfig` or `ip addr`.**

## Windows (>=Vista)

https://github.com/trojan-gfw/trojan/releases/latest

Download and install [vc_redist.x64.exe](https://aka.ms/vs/16/release/vc_redist.x64.exe) before running the Windows binary.

## macOS

Install [homebrew](https://brew.sh) and run commands

```bash
brew tap trojan-gfw/homebrew-trojan
brew install trojan
```

Use `brew services` to launch at login.

Alternatively, download the [binary release](https://github.com/trojan-gfw/trojan/releases/latest)

## Docker

The following command launches a basic trojan Docker container, bind-mounts the config file, and exposes port 443. You will have to edit the config file and modify the mount option to suit your own needs.

```bash
sudo docker run -it --name trojan \
     --mount type=bind,source=/etc/trojan/config.json,target=/config/config.json
     -p 443:443
     trojangfw/trojan
```

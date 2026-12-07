# CoopVPN

CoopVPN desktop VPN client based on Bitmask VPN.

Built and tested on Artix Linux.

## Repositories

This project uses two repositories:

| Repository | Purpose |
|---|---|
| [coopvpn-vpn](https://github.com/OGDR/coopvpn-vpn) | Application source code and CoopVPN branding |
| [coopvpn-vpn-git](https://github.com/OGDR/coopvpn-vpn-git) | PKGBUILD for building and installing the application |

## Installation

### 1. Get the source code

    git clone https://github.com/OGDR/coopvpn-vpn.git

### 2. Get the PKGBUILD

    git clone https://github.com/OGDR/coopvpn-vpn-git.git
    cd coopvpn-vpn-git

### 3. Build and install

    makepkg -si

The PKGBUILD handles building and installing CoopVPN.

## Platform

- Artix Linux (built and tested)
- Arch Linux

## Uninstall

    sudo pacman -R coopvpn-vpn-git

## License

GPL-3.0

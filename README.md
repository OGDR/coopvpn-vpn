CoopVPN Desktop Client
A CoopVPN-branded desktop VPN client based on Bitmask VPN, developed by the LEAP Encryption Access Project.
This repository contains the application source code with CoopVPN provider configuration and custom GUI branding.
Features
CoopVPN provider configuration
Custom CoopVPN GUI theme and artwork
Qt 6 desktop interface
OpenVPN integration
Linux desktop support
Building
This project is built and tested on Artix Linux and is intended for Arch-based distributions.
Requirements
Go
Qt 6
Qt 6 development tools
Make
Git
OpenVPN
Python
Build from Source
Clone the repository:
git clone https://github.com/OGDR/coopvpn-vpn.git
cd coopvpn-vpn
Build:
export PROVIDER=coopvpn
export LRELEASE=/usr/lib/qt6/bin/lrelease

make vendor
make build
Packaging and Installation
The PKGBUILD is maintained in a separate repository:
https://github.com/OGDR/coopvpn-vpn-git
Artix Linux
Install the required build tools:
sudo pacman -S --needed base-devel git
Clone the packaging repository:
git clone https://github.com/OGDR/coopvpn-vpn-git.git
cd coopvpn-vpn-git
Build and install CoopVPN:
makepkg -si
Arch Linux
The same PKGBUILD is intended for Arch Linux. Follow the installation instructions above.
Uninstall
sudo pacman -R coopvpn-vpn-git
Credits
LEAP Encryption Access Project
Original Bitmask VPN
CoopVPN
License
GPL-3.0. See the LICENSE file.

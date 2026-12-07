CoopVPN Desktop Client
CoopVPN-branded desktop VPN client based on Bitmask VPN.
About
This is a customized Bitmask VPN client featuring CoopVPN provider configuration and custom GUI branding.
Built and tested on Artix Linux.
Installation
The PKGBUILD is available here:
https://github.com/OGDR/coopvpn-vpn-git
Install the build dependencies:
sudo pacman -S --needed base-devel git
Clone the PKGBUILD repository:
git clone https://github.com/OGDR/coopvpn-vpn-git.git
cd coopvpn-vpn-git
Build and install:
makepkg -si
Supported Distributions
Artix Linux (built and tested)
Arch Linux (intended)
Uninstall
sudo pacman -R coopvpn-vpn-git
Credits
LEAP
Bitmask VPN
CoopVPN
License
GPL-3.0

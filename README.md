<h1 align="center">VEGA Plymouth Theme</h1>

<p align="center">
<img src="preview/logo.gif" width="240" alt="preview gif">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Maintained%3F-Yes-green?style=for-the-badge" alt="Maintained">
  <img src="https://img.shields.io/github/issues/B0redBanana/vega-plymouth-theme?color=violet&style=for-the-badge" alt="Issues">
<img src="https://img.shields.io/github/license/B0redBanana/vega-plymouth-theme?style=for-the-badge" alt="License">
<img src="https://img.shields.io/github/stars/B0redBanana/vega-plymouth-theme?style=for-the-badge" alt="Stars"><br>
<a href="https://steamcommunity.com/groups/VEGA-Gaming-Group">
  <img src="https://img.shields.io/badge/Steam-VEGA-1b2838?style=for-the-badge&logo=steam" alt="VEGA Steam group">
</a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#manual-installation">Manual Installation</a>
</p>

## What is Plymouth?

[Plymouth](http://www.freedesktop.org/wiki/Software/Plymouth) is a project from Fedora and now listed among the [freedesktop.org's official resources](https://www.freedesktop.org/wiki/Software/#graphicsdriverswindowsystemsandsupportinglibraries) providing a flicker-free graphical boot process. It relies on [kernel mode setting](https://wiki.archlinux.org/index.php/Kernel_mode_setting) (KMS) to set the native resolution of the display as early as possible, then provides an eye-candy splash screen leading all the way up to the login manager.

## Prerequisites

To use the theme, you need to have Plymouth installed and configured on your system. If it isn't already installed and configured, consult your distribution's documentation. For example:

- [ArchWiki: Plymouth](https://wiki.archlinux.org/title/Plymouth) 

- [Ubuntu Wiki: Plymouth](https://wiki.ubuntu.com/Plymouth)



## Quick Start

```bash
git clone https://github.com/B0redBanana/vega-plymouth-theme.git
cd vega-plymouth-theme
./install.sh
```

Or [download the ZIP](https://github.com/B0redBanana/vega-plymouth-theme/archive/refs/heads/main.zip), extract it and run `install.sh` inside the folder.

## Manual Installation

Run these from the repository folder. Replace `vega-small` with the size you want.

**1. Copy the theme**

```bash
sudo cp -r vega/vega-small /usr/share/plymouth/themes/
```

**2. Set as your default:**

For *Arch Linux* & *Fedora*: 

```bash
sudo plymouth-set-default-theme -R vega-small
```

For *Debian* & *Ubuntu*: 

```bash
sudo update-alternatives --install /usr/share/plymouth/themes/default.plymouth default.plymouth /usr/share/plymouth/themes/vega-small/vega-small.plymouth 100
sudo update-alternatives --config default.plymouth
sudo update-initramfs -u
```

## Tested on

- Linux Mint 22.3
- Fedora 44
- Manjaro 26.1

Tested resolutions:

- 1920×1080

## License

Code and configuration are licensed under [GPL-3.0](LICENSE). Artwork terms are in [ASSET-LICENSE](ASSET-LICENSE).

### This is my first actual GitHub project, so if anyone has tips and feedback and how to properly do things, please let me know :) Feel free to [open an issue](https://github.com/B0redBanana/vega-plymouth-theme/issues).

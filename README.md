## Update system
> First of all, update your system.

## Change your hostname
```
echo "yourhostname" >> /etc/hostname
```

# Install RPM Fusion
https://rpmfusion.org/Configuration

# Install multimedia
https://rpmfusion.org/Howto/Multimedia

# Workstation
**Packages to install and remove**
```
sudo dnf install ibus ibus-bamboo qemu virt-manager dnsmasq vde2 dmidecode swtpm android-tools default-fonts-cjk gnome-tweaks flatseal btop vim adw-gtk3-theme nethogs lm_sensors steam mangohud clang thunderbird nextcloud-client jetbrains-mono-fonts-all ibm-plex-fonts-all --skip-unavailable && sudo dnf remove gnome-connections gnome-maps mediawriter gnome-boxes yelp rhythmbox gnome-system-monitor nano gnome-shell-extension-apps-menu gnome-shell-extension-appindicator gnome-shell-extension-background-logo gnome-shell-extension-launch-new-instance gnome-shell-extension-places-menu gnome-shell-extension-window-list -y && sudo dnf in vim-default-editor -y
```

# KDE
```
sudo dnf install fcitx5 fcitx5-gtk fcitx5-qt fcitx5-unikey fcitx5-configtools haruna qemu virt-manager dnsmasq vde2 dmidecode swtpm android-tools default-fonts-cjk btop vim kalk nethogs lm_sensors steam mangohud clang thunderbird nextcloud-client jetbrains-mono-fonts-all ibm-plex-fonts-all --skip-unavailable && sudo dnf remove mediawriter dragon nano kcalc kaddressbook kleopatra kmahjongg kmail kmines kmouth kontact korganizer ktnef libreoffice* akregator neochat -y && sudo dnf in vim-default-editor -y
```

# Silverblue
**Packages to install** 
```
rpm-ostree install ibus-bamboo qemu virt-manager dnsmasq vde2 dmidecode swtpm android-tools default-fonts-cjk gnome-tweaks btop neovim adw-gtk3-theme syncthing jetbrains-mono-fonts-all ibm-plex-fonts-all vercel-geist-mono-fonts steam mangohud nextcloud-client 
```

**Packages to remove**
```
rpm-ostree override remove yelp gnome-system-monitor nano nano-default-editor default-editor gnome-shell-extension-apps-menu gnome-shell-extension-background-logo gnome-shell-extension-launch-new-instance gnome-shell-extension-places-menu gnome-shell-extension-window-list gnome-clasic-session
```

# Systemd service
```
sudo systemctl enable virtqemud virtnetworkd virtstoraged virtnwfilterd
```
  
## Electron Apps
> This is optional but I like wayland

```
nvim /etc/environment
```
```
ELECTRON_OZONE_PLATFORM_HINT=auto
```

## Setup TPM2
**Find your encrypt UUID**
```
lsblk -pf /dev/nvme0n1
```

**Enroll TPM**
```
systemd-cryptenroll /dev/disk/by-uuid/encryptpartitionuuid --tpm2-pcrs=7 --tpm2-device=auto
```
> Replace encryptpartitionuuid with encrypt drive's UUID, usually it's _/dev/nvme0n1p3_ if you use ssd

## Troubleshooting
**Nvidia** 
* When you first install or sometime update your system, there will be a mismatch between kernel and nvidia driver make it won't load. If that the case then use this command.
```
sudo akmods --force --rebuild
```

**Firefox**
* Remove fedora search from firefox
```
sudo rm -f /usr/lib64/firefox/browser/defaults/preferences/firefox-redhat-default-prefs.js
```

**Steam**
* If you have a low fps in vulkan games, for me like Counter Strike 2 despite the game use dedicated GPU as primary render instead of integrated GPU, use this command in Launch Option:
```
VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/nvidia_icd.x86_64.json %command%
```

**Gnome**
* 'Log Out...' button dissappear?
```
gsettings set org.gnome.shell always-show-log-out true
```

* Turn on hdr in GDM
> Copy monitors.xml to /etc/xdg/ after you turn hdr on in Gnome, and monitors.xml need to contains "bt2100".
```
sudo cp ~/.config/monitors.xml /etc/xdg/
```

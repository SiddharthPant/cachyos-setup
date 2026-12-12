[Guide home](../README.md) · Step 1 of 4

# Install CachyOS on a dedicated disk

The goal is a clean system that boots into a text login. You'll choose **Limine**, **Btrfs** and **No Desktop**. Everything graphical comes later.

## Before you reboot

- [ ] Copy documents, local projects, unpushed changes, browser data, game saves, recording profiles and anything else you can't replace to **another device**. Keep credentials and recovery keys in a secure backup.
- [ ] Open a few files from the backup. Disconnect backup drives and, if practical, other drives you won't be installing to.
- [ ] Download the [CachyOS Desktop ISO and verify its checksum](https://wiki.cachyos.org/cachyos_basic/download/). Use the checksum for the exact download.
- [ ] Prepare an [8 GB or larger USB stick](https://wiki.cachyos.org/installation/installation_prepare/). Flashing an image erases the stick. If you already use Ventoy, copy the verified ISO to its data partition.
- [ ] Decide whether you want hibernation. I reserve space for disk swap during installation and [switch from zram to zswap](hibernate.md) once the desktop works. Disk swap and the hibernation image in this layout are **unencrypted** and can contain sensitive data.

## Boot the live USB

Use UEFI mode with CSM and Secure Boot disabled for this install, as described in the [CachyOS UEFI instructions](https://wiki.cachyos.org/installation/installation_on_root/). Check recovery requirements for any existing encrypted OS before changing firmware settings.

Choose the USB's **UEFI** entry from the firmware boot menu. Once the live desktop opens, connect to Ethernet or Wi-Fi and run these checks in its terminal.

```bash
efibootmgr -v
lsblk -o NAME,TYPE,SIZE,MODEL,TRAN,FSTYPE,MOUNTPOINTS
```

If EFI variables are unsupported, reboot and select the UEFI entry. Find the **disk** row by **model and size**. The indented rows are its partitions. Identify the USB stick too. Disk names can change across boots.

> [!CAUTION]
> Creating a new partition table replaces the disk's existing layout. Stop if two disks look alike, if the backup is still on the target, or if you need to preserve even one partition on that disk.

## Choose the partitions

Launch the installer, select **Limine**, set your language, region and keyboard, then choose **Manual partitioning**. On the verified target disk only, select **New partition table → GPT**.

**Leave zram at its defaults through first boot and desktop setup.** In the [hibernation guide](hibernate.md#2-set-up-resume-and-compression), I disable zram, enable zswap as a compressed cache for disk swap and configure resume.

Create the rows in order. I include the middle row so the system can write the hibernation image to disk before powering off. Skip that row if you're keeping zram without hibernation.

| Purpose | Size | Filesystem | Mount point | Flag |
| --- | --- | --- | --- | --- |
| EFI system partition for Limine, kernels and snapshot boot files | At least 4096 MiB (4 GiB) | FAT32 | `/boot` | `boot` |
| Optional disk swap | See sizing below | `linuxswap` | None | None |
| Root and home | Remaining space | Btrfs | `/` | None |

**Sizing swap.** For hibernation, budget roughly the size of RAM plus room for swap already in use. For example, a desktop with 16 GiB RAM could reserve 20 GiB (20480 MiB). This is a planning estimate. The image must fit in the available space on one swap device.

Let the installer create the Btrfs subvolumes. The usual layout separates `/home` from the root filesystem so an OS rollback leaves personal files alone. We'll confirm that after boot.

## Select No Desktop

Choose **No Desktop** and click **Next**. On **Packages** (titled **Additional packages**), make these selections before continuing to **Users**.

### At the top of Packages

- Expand **CachyOS Packages** and uncheck only `cachyos-micro-settings`. Keep the other five packages.
- Uncheck the whole **CachyOS shell configuration** group if it's selected. I use plain Bash without the Fish or Zsh presets.
- Expand **Base-devel + Common packages** with the arrow. **Keep the group selected.** A box showing `…` means some items inside are unchecked.

### Uncheck 17 packages under Base-devel + Common packages

These are the packages I **skip**. To match my install, expand the six groups below in order and leave every box named in the right column **unchecked**.

| Group to expand | Boxes to clear |
| --- | --- |
| **Network** | **Uncheck** `iwd`, `modemmanager`, `usb_modeswitch`, `xl2tpd` |
| **packages management** | **Uncheck** `shelly` |
| **desktop integration** | **Uncheck** `vlc-plugins-all` |
| **filesystem** | **Uncheck** `nilfs-utils` |
| **fonts** | **Uncheck** `awesome-terminal-fonts`, `cantarell-fonts`, `ttf-bitstream-vera`, `ttf-opensans`, `ttf-meslo-nerd` |
| **Some applications selection** | **Uncheck** `alacritty`, `glances`, `nano-syntax-highlighting`, `micro`, `nano` |

**Prefer Nano?** Keep `nano` and `nano-syntax-highlighting` checked. I'm a Vimmer for life, so I skip both. That's just personal preference.

**Leave everything else checked**, including `nfs-utils` in **filesystem**. You can leave **firewall**, **bluetooth**, **audio**, **hardware** and **power** alone. You can [review the full list of checked packages](#what-calamares-installs) before leaving this screen.

This leaves me with NetworkManager and `wpa_supplicant` for Wi-Fi, Vim for editing from the console and `btop` for monitoring. I add Ghostty and mpv later. Keep the modem or VPN packages if your connection needs them.

**Why I uncheck Shelly.** When I tried Shelly 3.4.2, the provider list showed the same package name several times without saying which repository each entry came from. It also asked whether to install a dependency I'd already named in the command. I found it much more straightforward to use `pacman` for CachyOS and Arch packages and [`paru` for the AUR](apps.md#community-packages).

### Below the common packages

| Group | My selection |
| --- | --- |
| Desktop environments and window managers | Leave **all** unchecked, including **Hyprland**. We'll [install Hyprland ourselves](02-desktop.md) with uwsm and greetd. |
| **Firefox and language package** | Keep `firefox` and `firefox-i18n-$LOCALE` checked. Calamares adds a matching language pack when available. |
| **Printing-Support** and **Support for HP Printer/Scanner** | Leave both unchecked unless you need them. |
| **Accessibility Tools** | I left this unchecked. Keep any tools you use. |
| **Plymouth** | **Uncheck the whole group** at the bottom. All three boxes (`plymouth`, `cachyos-plymouth-bootanimation` and `cachyos-plymouth-theme`) should be empty. |

**Why I skip Plymouth.** My machine boots so quickly that the splash screen barely has time to appear. The animation adds about four seconds to my boot, and I'd rather get straight to the login prompt.

## What Calamares installs

Before clicking **Next**, compare the boxes you left checked with the list below. If you kept extras like Nano, you'll see those checked too.

<details>
<summary>Packages I leave checked, in installer order</summary>

Calamares adds the [base system](https://github.com/CachyOS/cachyos-calamares/blob/cachyos/src/modules/pacstrap/pacstrap.conf), hardware-specific drivers and dependencies separately.

| Calamares group | Checked packages |
| --- | --- |
| **CachyOS Packages** | `cachyos-hello`, `cachyos-kernel-manager`, `cachyos-packageinstaller`, `cachyos-settings`, `cachyos-wallpapers` |
| **Network** | `dnsmasq`, `dnsutils`, `ethtool`, `networkmanager`, `networkmanager-openvpn`, `nss-mdns`, `wpa_supplicant`, `wireless-regdb` |
| **firewall** | `ufw`, `ufw-extras` |
| **bluetooth** | `bluez`, `bluez-hid2hci`, `bluez-libs`, `bluez-utils`, `bluez-obex` |
| **packages management** | `pacman-contrib`, `pkgfile`, `rebuild-detector`, `reflector` |
| **desktop integration** | `accountsservice`, `bash-completion`, `ffmpegthumbnailer`, `gst-libav`, `gst-plugin-dav1d`, `gst-plugin-pipewire`, `gst-plugins-bad`, `gst-plugins-ugly`, `libdvdcss`, `libgsf`, `libopenraw`, `plocate`, `poppler-glib`, `xdg-user-dirs`, `xdg-utils` |
| **filesystem** | `efitools`, `nfs-utils`, `smartmontools`, `unrar`, `unzip` |
| **fonts** | `noto-fonts-emoji`, `noto-fonts`, `ttf-dejavu`, `ttf-liberation`, `noto-fonts-cjk` |
| **audio** | `alsa-firmware`, `alsa-plugins`, `alsa-utils`, `pavucontrol`, `pipewire-pulse`, `wireplumber`, `pipewire-alsa`, `realtime-privileges` |
| **hardware** | `dmidecode`, `dmraid`, `hdparm`, `hwdetect`, `linux-firmware`, `lsscsi`, `mesa-utils`, `mtools`, `sg3_utils`, `sof-firmware` |
| **power** | `cpupower`, `power-profiles-daemon`, `upower` |
| **Some applications selection** | `btop`, `duf`, `fsarchiver`, `git`, `hwinfo`, `meld`, `fastfetch`, `pv`, `python-defusedxml`, `python-packaging`, `rsync`, `wget`, `ripgrep`, `vim`, `openssh` |
| **Firefox and language package** | `firefox` and `firefox-i18n-$LOCALE` where available |

The installer calls the DNS utilities `dnsutils`. On my installation `bind` provides them.

</details>

With **No Desktop**, I still get networking, audio, Bluetooth and build tools. Firefox and Meld are ready to open once [Hyprland is running](02-desktop.md#test-from-a-text-login). I checked the packages below against my install log.

| Component | Packages included on my install |
| --- | --- |
| Console and build tools | `base`, `base-devel`, `bash`, `bash-completion`, `sudo`, `vim`, `git`, `curl`, `python`, `openssh` |
| Networking and firewall | NetworkManager with `wpa_supplicant`, `systemd-resolved`, `ufw` and `ufw-extras` |
| Audio | `pipewire`, `pipewire-audio`, `pipewire-pulse`, `pipewire-alsa`, `wireplumber`, `pavucontrol` and `realtime-privileges` |
| Bluetooth | `bluez` and `bluez-utils`. Calamares enabled the Bluetooth service. |
| Kernels and headers | `linux-cachyos`, `linux-cachyos-headers`, `linux-cachyos-lts`, `linux-cachyos-lts-headers` |
| Hardware support | `linux-firmware`, `mkinitcpio` and [`chwd`](https://wiki.cachyos.org/features/chwd/chwd/), which selects drivers for your hardware |
| Btrfs and Limine | `btrfs-progs`, `btrfs-assistant`, `limine`, `limine-mkinitcpio-hook`, `snapper`, `snap-pac`, `cachyos-snapper-support` and `limine-snapper-sync` |
| Power and monitoring | `power-profiles-daemon`, `btop` and `lm_sensors`. The kernel manager also brought in `scx-manager`, `scx-scheds` and `scx-tools`. |

<details>
<summary>Other tools installed as dependencies</summary>

- **Command line** — `fd`, `jq`, `cpio` and `libnewt`.
- **Desktop integration** — `xdg-desktop-portal-gtk`, `libnotify`, `libsecret`, `gsettings-desktop-schemas` and `dconf`.
- **Icons and sound** — `adwaita-icon-theme`, `adwaita-cursors`, `hicolor-icon-theme`, `libpulse`, `libcanberra` and `sound-theme-freedesktop`.

</details>

**Why I keep one kernel.** The [desktop installer](https://github.com/CachyOS/cachyos-calamares/blob/cachyos/src/modules/netinstall/netinstall.yaml) installed both `linux-cachyos` and `linux-cachyos-lts` automatically. There's no kernel checkbox on this screen.

If an update breaks my system, I can use Limine to [boot a Btrfs snapshot](04-checks.md#if-a-system-update-breaks-boot) from before the update. That's enough for me, so I removed the LTS kernel later. You can keep both if you want to try a different kernel with your current system.

## Finish the installation

1. Click **Next**. Create your own username, strong login password and computer name. Make sure your user can administer the system.
2. **Read the final summary.** Check the model and capacity again. Every format operation, the EFI partition and the bootloader must belong to the intended disk.
3. Install, reboot and remove the USB when prompted. Keep it for recovery.

**Checkpoint** — You should see a text login. Enter your username, then your password. Linux doesn't echo the password on this screen.

[Guide home](../README.md) · [Next → First boot and Hyprland](02-desktop.md)

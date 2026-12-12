[Guide home](../README.md) · Optional

# Pick your apps

These are the groups I use. Install only the ones you need, after a full system update. If a package isn't available, check its name with `pacman -Ss` or the [CachyOS package search](https://packages.cachyos.org/) before continuing.

## Development

The [base install](01-install.md#what-calamares-installs) already includes Git, Vim, Meld, `ripgrep`, `fd`, `jq` and `btop`. I add system runtimes for graphical editors and use [mise](https://mise.jdx.dev/getting-started.html) for project-specific versions.

```bash
sudo pacman -S --needed \
  neovim tree-sitter-cli github-cli lazygit mise go nodejs npm rust \
  fzf bat eza zoxide yq 7zip tree tmux
```

For Bash, add `eval "$(mise activate bash)"` once to `~/.bashrc`. Open a new terminal and check `mise doctor`. Review any project's `mise.toml` before trusting it. For graphical editors and Git tools, I add `code`, `zed` and `gitg`.

## Files, documents and media

**Files and office**

```bash
sudo pacman -S --needed \
  nautilus ghostty-nautilus sushi file-roller zip baobab gvfs gvfs-mtp \
  gnome-disk-utility gnome-text-editor okular ebook-tools libreoffice-fresh
```

**Video, music and images**

```bash
sudo pacman -S --needed \
  mpv yt-dlp gst-plugins-good loupe snapshot libheif \
  strawberry spotify-launcher
```

**Recording and editing**

```bash
sudo pacman -S --needed obs-studio-browser kdenlive frei0r-plugins qt6-multimedia
```

I use the OBS build with browser sources. Review any proposed replacement if you already have OBS. In OBS, try a PipeWire screen capture and a short recording with audio. For Kdenlive, add `noise-suppression-for-voice` for denoising or `python-openai-whisper` for local speech recognition if needed.

**Default apps**

After installing the corresponding apps, run the lines you want as your own user in the desktop session. [xdg-mime](https://man.archlinux.org/man/xdg-mime.1.en) stores your choices per user.

```bash
xdg-mime default firefox.desktop x-scheme-handler/http x-scheme-handler/https text/html
xdg-mime default okularApplication_pdf.desktop application/pdf
xdg-mime default org.gnome.Loupe.desktop image/png image/jpeg image/webp
xdg-mime default libreoffice-writer.desktop application/vnd.openxmlformats-officedocument.wordprocessingml.document
xdg-mime default libreoffice-calc.desktop application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
xdg-mime query default application/pdf
```

## Appearance and title bars

I use IBM Plex, the Adwaita cursor and dark GTK apps. Install the theme packages you want before setting preferences in an active session.

```bash
sudo pacman -S --needed ttf-ibm-plex adw-gtk-theme qt6ct breeze breeze-icons
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'
gsettings set org.gnome.desktop.interface cursor-size 24
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
gsettings set org.gnome.desktop.interface gtk-theme 'adw-gtk3-dark'
gsettings set org.gnome.desktop.interface font-name 'IBM Plex Sans 11'
gsettings set org.gnome.desktop.interface monospace-font-name 'IBM Plex Mono 10'
```

To use `qt6ct`, set `export QT_QPA_PLATFORMTHEME=qt6ct` in your existing `~/.config/uwsm/env` file, creating the directory and file if needed. Sign out and back in, then select Breeze in `qt6ct`.

<details>
<summary>Optional · Add hyprbars with hyprpm</summary>

[Hyprland plugins](https://wiki.hypr.land/hyprland-plugins/using-plugins/) run inside the compositor. Review the [official plugin sources](https://github.com/hyprwm/hyprland-plugins) first. Install build tools, then run `hyprpm` as your regular user inside Hyprland.

```bash
sudo pacman -S --needed hyprpm cmake meson ninja glaze hyprland-protocols hyprwayland-scanner
hyprpm update
hyprpm add https://github.com/hyprwm/hyprland-plugins
hyprpm enable hyprbars
hyprpm reload
hyprctl plugin list
```

If you want it on every login, add `hl.exec_cmd("hyprpm reload")` inside the existing `hyprland.start` handler. Run `hyprpm update` after Hyprland upgrades. If compatibility breaks, disable the plugin and remove the autostart entry until the versions match.

</details>

## Rootless Podman

```bash
sudo pacman -S --needed podman podman-compose aardvark-dns
grep "^$(id -un):" /etc/subuid /etc/subgid
```

Your user needs an assigned range in **both** files. If either is missing, follow the [rootless setup instructions](https://wiki.archlinux.org/title/Podman) to allocate non-overlapping ranges before continuing.

Test as your normal user without `sudo`.

```bash
podman info --format '{{.Host.Security.Rootless}}'
podman run --rm docker.io/library/hello-world
```

Expect `true` and a successful test container. Using a fully qualified image name makes the registry explicit.

- For a GUI, install `podman-desktop`.
- For scripts that call `docker`, consider `podman-docker` only if you're comfortable replacing the Docker CLI. Check for package conflicts first.
- For applications that require the API, use `systemctl --user enable --now podman.socket`. Keep the [API socket](https://docs.podman.io/en/latest/markdown/podman-system-service.1.html) private. Access allows running code as your user.

## Hardware extras

- **GPU monitoring** — I added `nvtop` for a live view of GPU use.
- **JACK applications** — I added `pipewire-jack` and `rtkit` to the existing PipeWire setup. Review the prompt to replace `jack2` if you already use it.

<details>
<summary>Optional · Supported Razer devices</summary>

Check the [OpenRazer device list](https://openrazer.github.io/) first. Calamares supplied the headers for both CachyOS kernels. If you changed kernels, make sure you have the corresponding headers before building the driver with DKMS.

```bash
sudo pacman -S --needed dkms openrazer-daemon openrazer-driver-dkms python-openrazer
getent group openrazer
```

If the group exists, run `sudo usermod -aG openrazer "$USER"` as your regular login user. Reboot so the new group and driver take effect. Then check the driver and start the user service.

```bash
dkms status
systemctl --user enable --now openrazer-daemon.service
```

</details>

## Community packages

The [Arch User Repository](https://wiki.archlinux.org/title/Arch_User_Repository) contains user-maintained build recipes. Review the PKGBUILD, install hooks, sources and dependencies for each package. Calamares already installed `base-devel`. I added `paru` from the CachyOS repository with `sudo pacman -S --needed paru`. Run `paru` as your regular user.

| Use | Package to review |
| --- | --- |
| Bluetooth settings in the shell | `overskride-bin` |
| Controls for supported Razer devices | `razergenie` |
| mpv controls and thumbnail previews | `mpv-uosc` and `mpv-thumbfast-git` |
| Markdown preview | `inlyne-bin` |
| Record an individual OBS source | `obs-source-record` |

For example, to add the Bluetooth settings app, run `paru -S --needed overskride-bin`.

If you use [uosc](https://github.com/tomasklaen/uosc), check `pacman -Ql mpv-uosc`. On the package layout with files under `/usr/share/mpv`, link the script and fonts into your profile. Check existing destinations first. Skip any you already manage.

```bash
mkdir -p ~/.config/mpv/scripts ~/.config/mpv/fonts
ln -sT /usr/share/mpv/scripts/uosc ~/.config/mpv/scripts/uosc
ln -sT /usr/share/mpv/fonts/uosc_icons.otf ~/.config/mpv/fonts/uosc_icons.otf
ln -sT /usr/share/mpv/fonts/uosc_textures.ttf ~/.config/mpv/fonts/uosc_textures.ttf
```

If `pacman -Ql mpv-thumbfast-git` shows a script in `/etc/mpv/scripts`, let mpv load it there. Open a local video and hover over the timeline to test previews.

[Guide home](../README.md) · [Gaming](gaming.md) · [Storage and sharing](storage.md)

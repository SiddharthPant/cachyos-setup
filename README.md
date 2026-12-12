# CachyOS with Hyprland and Quickshell

I start with **No Desktop** in the CachyOS installer, boot to a text console, then build a Wayland desktop a piece at a time. Limine gives me a way to boot Btrfs snapshots after an update. A text greeter starts Hyprland through uwsm, and Quickshell provides the bar, launcher and notifications.

![My CachyOS desktop running Hyprland with the Quickshell bar and app launcher open](assets/desktop.jpg)

**I tailored this guide to my hardware and personal preferences.** Before you start, check your CPU, GPU, RAM and disk layout. Adapt the steps to your machine and how you like to use it, or ask an AI agent to help you decide what to change or skip.

**[Start with the installer →](guide/01-install.md)** · [Already running CachyOS?](guide/02-desktop.md) · [Just here for Quickshell?](guide/03-quickshell.md)

> [!WARNING]
> The install chapter erases one entire disk and uses **unencrypted** storage. If you're keeping an existing OS or need encryption, use the [CachyOS installation guide](https://wiki.cachyos.org/installation/installation_on_root/) for partitioning. You can still follow the desktop chapters on a compatible installation.

## The short route

Keep the guide open on a second device until you can launch Firefox in [your first Hyprland session](guide/02-desktop.md#test-from-a-text-login).

| Step | What you'll do | How you'll know it worked |
| --- | --- | --- |
| [1 · Install CachyOS](guide/01-install.md) | Partition the disk, choose [No Desktop](guide/01-install.md#select-no-desktop) and [review the packages](guide/01-install.md#what-calamares-installs) | You can log in at a text prompt |
| [2 · First boot and Hyprland](guide/02-desktop.md) | Update the system, test Hyprland with uwsm, then set up greetd, tuigreet and GNOME Keyring | Your password logs you in and unlocks the login keyring |
| [3 · Add Quickshell](guide/03-quickshell.md) | Install just the shell from my public dotfiles and add shortcuts | **Super + Space** opens the launcher |
| [4 · Test and recover](guide/04-checks.md) | Check the desktop, restore your own files and learn the fallback paths | You know how to return to a console if a change breaks login |

**Decide about hibernation before partitioning.** For the simplest setup, keep the default compressed swap in RAM. For the disk-backed setup I use, reserve a swap partition in step 1. Configure it after the desktop works.

## My Quickshell widgets

I built these widgets into my [Quickshell bar](guide/03-quickshell.md). Click the coffee cup to keep the screen awake or the mouse battery indicator to change DPI and polling rate.

<table>
<tr>
<td width="54%" valign="top">
<p><strong>Audio &amp; media</strong></p>
<img src="assets/widgets/media.png" alt="Quickshell playback controls and per-app volume below the song title in the panel">
<p>Click the song title for playback controls or the speaker icon for the <a href="assets/widgets/audio.png">full audio mixer</a>.</p>
</td>
<td width="46%" valign="top">
<p><strong>Caffeine · Keep Awake</strong></p>
<p><img src="assets/widgets/caffeine.png" alt="Keep Awake timer presets below the coffee cup button in the panel"></p>
<p><strong>OpenRazer mouse controls</strong></p>
<img src="assets/widgets/openrazer.png" alt="Battery level, DPI presets and polling rates below the mouse battery button in the panel">
</td>
</tr>
</table>

## Optional parts of my setup

| If you want… | Follow… |
| --- | --- |
| Compressed swap backed by disk, hibernation and NVIDIA video memory preservation | [zswap and hibernation](guide/hibernate.md) |
| Steam, Proton, MangoHud, performance profiles and an optional scheduler | [Gaming](guide/gaming.md) |
| Editors, developer tools, rootless Podman, OBS, Kdenlive and desktop apps | [Apps and containers](guide/apps.md) |
| An existing NTFS disk or a dedicated folder for a Mac on the same network | [Storage and sharing](guide/storage.md) |

## Before copying commands

- Use a Bash terminal as your own user. Only commands prefixed with `sudo` need administrator privileges. Run one block at a time and stop on errors.
- Open existing configuration files and change only the indicated lines. Save a copy before editing. Code blocks labelled as file settings belong in the named file.
- **Super** is usually the Windows key. A **TTY** is a text console. **Ctrl + Alt + F3** is your way back to one if the graphical session fails.
- Choose the keyboard, locale, displays and drivers that suit your machine. You can complete the base desktop without a GitHub account or anyone else’s dotfiles.

This is a community walkthrough for the CachyOS Desktop edition. The examples were checked in December 2026 against installed package files including Hyprland 0.57, uwsm 0.27 and Quickshell 0.3. CachyOS is a rolling release. When your files differ, start with the [CachyOS wiki](https://wiki.cachyos.org/) and the examples shipped with your packages.

## License

- **Guides and code.** The [MIT License](LICENSE) covers my original writing, commands and configuration examples in this README and `guide/`.
- **Screenshots.** [Creative Commons Attribution 4.0](assets/LICENSE) covers my original contributions to the screenshots in `assets/`. When sharing them, credit [SiddharthPant](https://github.com/SiddharthPant/cachyos-setup), link to [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and note any changes.

Third-party content visible in the screenshots, including wallpaper, icons and album art, remains subject to its own terms. These licenses apply only to this repository.

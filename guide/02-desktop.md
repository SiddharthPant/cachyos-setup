[← Install](01-install.md) · [Guide home](../README.md) · Step 2 of 4

# From first boot to a Hyprland desktop

At the [first text login](01-install.md#finish-the-installation), I update CachyOS and test Hyprland from the console. That way, if the login screen fails later, I already know how to start the desktop by hand.

**Already have a desktop?** Update first, save your current configuration and leave your existing login manager in place. Choose **Hyprland (uwsm-managed)** from its session list if available. Skip the greetd configuration. If you use GNOME Keyring, [check that it unlocks](#check-the-login-keyring) through your existing login manager.

## Update CachyOS from the console

If Wi-Fi didn't reconnect, run `nmtui` and pick **Activate a connection**. Once you're online, update the system.

```bash
sudo pacman -Syu
```

If the kernel or graphics driver changed, check that the update finished without errors and reboot before continuing.

I also enable [weekly package cache cleanup](https://man.archlinux.org/man/paccache.8.en). The timer comes with `pacman-contrib`, which we kept under **packages management**.

```bash
sudo systemctl enable --now paccache.timer
```

<details>
<summary>Optional · My Snapper retention settings</summary>

I keep the package snapshots that `snap-pac` creates around updates. To limit the space used by their boot files, I set the following values in `/etc/snapper/configs/root`.

```ini
TIMELINE_CREATE="no"
NUMBER_CLEANUP="yes"
NUMBER_LIMIT="8"
NUMBER_LIMIT_IMPORTANT="5"
```

Check `systemctl is-enabled snapper-cleanup.timer`. If disabled, enable it with `sudo systemctl enable --now snapper-cleanup.timer`. I check the [Snapper and Limine entries](04-checks.md#one-pass-through-the-desktop) after installing the desktop.

</details>

## Install Hyprland and Ghostty

If you chose different [base packages](01-install.md#what-calamares-installs), check that you have Firefox, the Noto fonts, the Adwaita icons and cursors, `libnewt`, `xdg-utils` and `xdg-desktop-portal-gtk`. Otherwise, go straight to the install command.

```bash
sudo pacman -S --needed \
  hyprland xorg-xwayland uwsm xdg-desktop-portal-hyprland \
  ghostty nautilus wl-clipboard ttf-ibm-plex
```

Check the shipped example and session entry.

```bash
ls /usr/share/hypr/hyprland.lua
grep '^Exec=' /usr/share/wayland-sessions/hyprland.desktop
```

These instructions use [Hyprland's Lua configuration](https://wiki.hypr.land/configuring/core/). If your package ships a different format, check its version and the matching wiki first.

## Give yourself a working terminal

The example configuration may point to apps you don't have. Make a personal copy so updates leave your choices alone. I use `vim` below. If you kept Nano, you can replace `vim` with `nano` in the editing commands.

```bash
mkdir -p ~/.config/hypr
cp --update=none /usr/share/hypr/hyprland.lua ~/.config/hypr/hyprland.lua
vim ~/.config/hypr/hyprland.lua
```

**New to Vim?** Press `i` to edit. Press **Esc**, type `:wq` and press **Enter** to save and quit. Use `:q!` to quit without saving.

If the file already existed, the copy command left it alone. In the shipped example, **edit the existing variables** in the programs section.

```lua
local terminal    = "ghostty"
local fileManager = "nautilus"
local menu        = "firefox"
```

For now the menu shortcut opens a browser, so you can read the rest of the guide on this machine. Adjust `kb_layout` under `input` to match your keyboard. Keep the generic monitor rule that selects the preferred mode and automatic positioning.

Check the file before starting the desktop. Look for `config ok` in the parsing result.

```bash
Hyprland --verify-config -c ~/.config/hypr/hyprland.lua
```

## Test from a text login

Log in locally on a free TTY as your normal user. Run this outside any graphical session, without `sudo`.

```bash
uwsm start -- hyprland.desktop
```

A wallpaper with no panel is expected. On the shipped example press **Super + Q** for Ghostty, **Super + E** for Files and **Super + R** for Firefox. **Super + C** closes the focused window. Custom configurations can use different bindings.

From Ghostty, run these checks.

```bash
uwsm check is-active && echo "Session active"
hyprctl configerrors
hyprctl monitors
```

Look for a running session, no configuration errors and the displays you expect. If Ghostty won't open, switch to **Ctrl + Alt + F3**, log in and check `command -v ghostty` and the terminal variable. See [recovery](04-checks.md#back-to-a-text-console) if needed.

Wait until the [keyring check](#check-the-login-keyring) before signing in to apps. For now, save your work and run `uwsm stop` from Ghostty to return to the console. This closes the graphical session.

## Add the login screen

For a **No Desktop** installation, install greetd and its text interface, tuigreet. Check that an existing login manager doesn't own `display-manager.service`.

```bash
sudo pacman -S --needed greetd greetd-tuigreet gnome-keyring
systemctl status display-manager.service
```

A missing unit is expected on a bare install. If a different manager is configured, keep it and use its session chooser. Otherwise, run `sudo vim /etc/greetd/config.toml`. Change the values in the existing sections without duplicating them. Keep the package's greeter account.

```toml
[terminal]
vt = 7

[default_session]
command = "tuigreet --time --asterisks --cmd 'uwsm start -- hyprland.desktop'"
user = "greeter"
```

Here **greetd** starts **tuigreet** on virtual terminal 7. After authentication, **uwsm** manages **Hyprland** as a user session. The `hyprland-uwsm.desktop` entry already starts uwsm, so pass the plain `hyprland.desktop` entry to the command above.

## Set up GNOME Keyring for greetd

**This step is required for my setup.** I use GNOME Keyring to store app credentials. If the login keyring stays locked, apps can keep asking for passwords you've already saved. I set up [automatic unlock](https://wiki.gnome.org/Projects/GnomeKeyring/Pam) before enabling greetd.

1. Log in on a second console and keep it open while you edit. Back up `/etc/pam.d/greetd`.
2. Look for `pam_gnome_keyring.so` in that file and the files it includes. If both entries below already run, continue to [Enable greetd](#enable-greetd).
3. On my install, `/etc/pam.d/greetd` includes `system-local-login` for both `auth` and `session`. If yours matches, use `sudo vim /etc/pam.d/greetd` to add only the missing lines. Preserve the existing rules.

Immediately after `auth include system-local-login`, add this line.

```text
auth optional pam_gnome_keyring.so
```

Immediately after `session include system-local-login`, add this line.

```text
session optional pam_gnome_keyring.so auto_start
```

**Keep the word [`optional`](https://man.archlinux.org/man/pam.d.5.en) in both lines.** It lets the rest of the login process succeed even if the keyring fails to unlock. That's why I check the keyring separately after login.

## Enable greetd

Enable the greeter for the **next boot**. Starting it immediately can interrupt the text login on TTY1.

```bash
sudo systemctl enable greetd.service
```

Sign out of the spare console and reboot. If necessary, use **Ctrl + Alt + F7** to reach the greeter. Log in with your password, open Ghostty with **Super + Q** and confirm `uwsm check is-active` succeeds.

## Check the login keyring

Before opening other apps or unlocking the keyring by hand, run this in Ghostty as your normal user. It reads only the keyring's [lock status](https://specifications.freedesktop.org/secret-service/latest/org.freedesktop.Secret.Collection.html).

```bash
busctl --user --auto-start=no get-property org.freedesktop.secrets \
  /org/freedesktop/secrets/collection/login org.freedesktop.Secret.Collection Locked
```

- **`b false`** means the keyring is unlocked. You can sign in to your apps.
- **`b true`** means it's locked. Check both PAM entries and make sure the **Login** keyring password matches your account password. Log out and back in with your password, then check again.
- **An error** means the check couldn't read the keyring. Check `systemctl --user status gnome-keyring-daemon.service` and confirm you logged in through the greeter.

> [!WARNING]
> If an app unexpectedly asks you to save a password again, cancel the prompt and check the keyring first. Avoid overwriting saved credentials or deleting an existing keyring to silence a prompt.

**Checkpoint** — Once Hyprland starts and the login keyring unlocks, save a copy of your working Lua file before adding the shell.

<details>
<summary>Optional · Larger console text</summary>

For a larger console font, install `terminus-font` and confirm that `/usr/share/kbd/consolefonts/ter-i28n.psf.gz` exists. In `/etc/vconsole.conf` set `FONT=ter-i28n`, preserving the keyboard settings. Check legibility after reboot.

</details>

[Hyprland and uwsm](https://wiki.hypr.land/useful-utilities/uwsm/) · [greetd configuration](https://man.archlinux.org/man/greetd.5.en) · [tuigreet options](https://github.com/tuigreet/tuigreet)

[← Install](01-install.md) · [Next → Quickshell](03-quickshell.md)

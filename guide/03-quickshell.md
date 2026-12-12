[← First boot and Hyprland](02-desktop.md) · [Guide home](../README.md) · Step 3 of 4

# Add the Quickshell bar and launcher

Quickshell runs a desktop shell written in QML. The package provides the runtime. The [shell configuration](https://github.com/SiddharthPant/dotfiles/tree/2d756be518a4975ff759845aa07c8d8e4cc5ce15/tools/quickshell/linux) supplies the bar, app launcher, notification center, audio controls, wallpaper picker and lock screen.

This chapter keeps the display, keyboard and terminal settings you just tested. It installs **only** the `quickshell` profile. You can also keep your own shell and go straight to [final checks](04-checks.md).

## Install the tools used by the widgets

I already had Git, Python, `pavucontrol` and the notification and sound libraries from [the base install](01-install.md#what-calamares-installs). If you're joining here, check those packages, PipeWire, WirePlumber and NetworkManager first. This chapter assumes [Hyprland with uwsm, Ghostty, `wl-clipboard` and the IBM Plex fonts](02-desktop.md).

```bash
sudo pacman -S --needed \
  quickshell hypridle hyprpicker go nm-connection-editor resources \
  libqalculate qalculate-qt ttf-nerd-fonts-symbols adw-gtk-theme
mkdir -p ~/Pictures/Wallpapers ~/Pictures/Screenshots
```

The shell handles notifications and graphical authorization prompts. Check your current autostart entries and keep just one notification daemon and one polkit agent. The Bluetooth and mouse settings buttons use optional utilities covered in [Apps](apps.md#community-packages).

## Preview the files before installing

Save a copy of `~/.config/hypr/hyprland.lua` and any existing `~/.config/quickshell` directory. Root snapshots usually exclude these. The commands below use a pinned public revision and a fresh folder. Use another unused name if you already have that folder.

```bash
git clone --depth 1 --sparse \
  --revision=2d756be518a4975ff759845aa07c8d8e4cc5ce15 \
  https://github.com/SiddharthPant/dotfiles.git ~/cachyos-dotfiles &&
cd ~/cachyos-dotfiles &&
git sparse-checkout set setup-tool tools/quickshell
```

Read `tools/quickshell/manifest.json`, the QML files and `setup-tool/main.go`. This is executable desktop code, including a screen locker and authorization dialogs. The theme switch can also edit existing GTK and Qt settings. Back up any custom themes before using it.

The repository uses `setup-tool` to copy files. Run its preview with the packaged Go toolchain from the clone's root.

```bash
go run ./setup-tool diff quickshell
```

Check that all destinations are inside `~/.config/quickshell/`. For an existing setup, move the old folder to a safe place if you want a clean start. Then install the profile as your own user.

```bash
go run ./setup-tool install quickshell
ls ~/.config/quickshell/{shell.qml,qmldir,LockShell.qml}
```

Keep the profile name on both commands. Omitting it selects every available profile. The files are copies. Review a new diff before reinstalling over your edits.

### Adapt the shell to your machine

The **Suspend** actions in `Launcher.qml` and `PowerPopup.qml` call `systemctl suspend-then-hibernate`. If you're keeping zram or haven't tested hibernation yet, change the command argument `"suspend-then-hibernate"` to `"suspend"` in both installed files. Change the launcher's matching subtitle too. Leave **Hibernate** alone until you've [tested disk resume](hibernate.md).

In the installed files under `~/.config/quickshell/`, look for the `username` property in `AuthScreen.qml`, the `currentUser` property in `LockShell.qml` and the username label in `PowerPopup.qml`. Set the value after the colon in each case to `Quickshell.env("USER") || ""`. This reads your login name from the session and removes the fixed fallback. Check that `echo "$USER"` prints your login name before testing the locker.

## Start the shell with Hyprland

In `~/.config/hypr/hyprland.lua` add the following once. If you already have a `hyprland.start` handler, put the command inside it. Check for duplicate key bindings first.

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("uwsm app -- quickshell")
end)

hl.bind("SUPER + Return", hl.dsp.exec_cmd("ghostty"))
hl.bind("SUPER + Space", hl.dsp.exec_cmd("qs ipc call launcher toggle"))
hl.bind("SUPER + N", hl.dsp.exec_cmd("qs ipc call notifications toggle"))
hl.bind("SUPER + SHIFT + E", hl.dsp.exec_cmd("uwsm stop"))
```

Run `hyprctl configerrors`. Once it's clear, save your work, log out with `uwsm stop` and sign back in. The startup handler runs on session start. A configuration reload alone won't start it.

```bash
qs ipc show
notify-send "Desktop test" "Quickshell received a notification"
```

Look for `launcher`, `notifications` and `audio` in the list. Try **Super + Space**, type `= 12 * 7` and expect `84`. Search for **Wallpaper** to choose an image from `~/Pictures/Wallpapers`.

| Shortcut in this guide | Action |
| --- | --- |
| Super + Return or Super + Q | Open Ghostty |
| Super + Space | Toggle the launcher |
| Super + N | Open notifications |
| Super + E | Open Files |
| Super + C | Close the focused window |
| Super + Shift + E | End the session |

The full personal Hyprland profile has different shortcuts. In particular, **Super + Q** closes a window there. This guide keeps the upstream binding.

## Add locking after the shell works

Save your work, check that you can log in on a second TTY and **log out of that TTY**. An open console can still be accessed while the desktop is locked. Run this command in Ghostty to test the lock screen. Unlock it with your account password before enabling automatic locking.

```bash
flock -n "$XDG_RUNTIME_DIR/quickshell-lock.lock" qs -n -p ~/.config/quickshell/LockShell.qml
```

If the locker fails, stop and check its terminal output. If you cannot unlock, log in as the same user on a different TTY and run `uwsm stop`. This ends the session and loses unsaved work.

If the test passes, use the following in `~/.config/hypr/hypridle.conf`. On an existing installation, merge the settings into the existing `general` block and adjust any existing timers.

```ini
general {
    lock_cmd = flock -n "$XDG_RUNTIME_DIR/quickshell-lock.lock" qs -n -p ~/.config/quickshell/LockShell.qml
    before_sleep_cmd = loginctl lock-session
    after_sleep_cmd = hyprctl dispatch 'hl.dsp.dpms({action = "on"})'
    inhibit_sleep = 3
}

listener {
    timeout = 300
    on-timeout = loginctl lock-session
}
```

Put `hl.exec_cmd("uwsm app -- hypridle")` inside the existing `hyprland.start` handler, after Quickshell. Add this separate binding alongside your other shortcuts.

```lua
hl.bind("SUPER + Escape", hl.dsp.exec_cmd("loginctl lock-session"))
```

Log out and back in. Test **Super + Escape** and unlock once more. Check that leaving the machine idle for five minutes locks it too. Test this before trusting it to protect an unattended desktop.

<details>
<summary>Optional · Clipboard history and screenshots</summary>

```bash
sudo pacman -S --needed cliphist grim slurp flameshot qt6-imageformats
```

Clipboard history stores copied text and images, which can include passwords or private data. If you want this, add the following **inside** the existing start handler.

```lua
hl.exec_cmd("uwsm app -- wl-paste --type text --watch cliphist store")
hl.exec_cmd("uwsm app -- wl-paste --type image --watch cliphist store")
```

Add the bindings you want alongside the other shortcuts. Restart the session to start the clipboard watchers.

```lua
hl.bind("SUPER + SHIFT + V", hl.dsp.exec_cmd("qs ipc call clipboard toggle"))
hl.bind("Print", hl.dsp.exec_cmd("flameshot gui"))
```

If Flameshot has trouble with screen capture, check the portal services in [final checks](04-checks.md). A simple alternative is `grim -g "$(slurp)" - | wl-copy` to copy a selected region.

</details>

[Quickshell configuration](https://quickshell.org/docs/v0.3.0/guide/introduction/) · [Hyprland bindings](https://wiki.hypr.land/configuring/core/binds/) · [hypridle](https://wiki.hypr.land/hypr-ecosystem/user/hypridle/)

[← First boot and Hyprland](02-desktop.md) · [Next → Test and recover](04-checks.md)

[← Quickshell](03-quickshell.md) · [Guide home](../README.md) · Step 4 of 4

# Test the desktop and know how to recover

Run these checks in Ghostty on the new desktop. Start with the parts you installed. A successful login with an empty wallpaper is enough for a minimal Hyprland session.

## One pass through the desktop

| Test | Expected result |
| --- | --- |
| `uwsm check is-active && echo "Session active"` | The message appears inside the session |
| `hyprctl configerrors` and `hyprctl monitors` | No errors, correct layout, scale and refresh rate |
| `chwd --list-installed` | The graphics profile matches your hardware. With the NVIDIA driver, check `nvidia-smi` and look for `Y` from `sudo cat /sys/module/nvidia_drm/parameters/modeset`. |
| `wpctl status` | The output and microphone you want are listed. Play audio and record a short sample. |
| `bluetoothctl show` and `sensors` | If you use Bluetooth, look for `Powered: yes`. Check that the sensors your board supports report readings. |
| Open a file picker and try sharing a window | A portal opens and lets you select a file or window |
| `qs ipc show`, **Super + Space** and **Super + N** | The Quickshell launcher and notifications respond if configured |
| **Super + Escape** after setting up hypridle | The screen locks and your password unlocks it |
| `findmnt -t btrfs -o TARGET,FSROOT` and `df -h /boot` | Root and home have separate subvolumes. The EFI partition has space for kernel updates. |
| `sudo snapper -c root list` and `sudo limine-snapper-list` | Snapshots appear after package changes on the Btrfs and Limine setup |
| `systemctl --failed` and `systemctl --user --failed` | Investigate any failed units before adding more services |

For extra displays, use `hyprctl monitors` to identify your own connectors and supported modes. Leave the generic fallback in place while adding [per-monitor rules](https://wiki.hypr.land/configuring/core/monitors/). Test one change at a time.

## Restore personal files

Restore projects, documents, wallpapers and saves from your backup. Bring back app settings one application at a time so you can tell which change caused a failure. Keep credentials, recovery keys and private configuration out of public repositories.

Try a normal reboot and sign in again. If you're adding [hibernation](hibernate.md), test it separately with saved work before enabling automatic sleep.

## Back to a text console

If the greeter loops or the desktop is blank, press **Ctrl + Alt + F3** and log in with your usual credentials. Try another free function key if that console is occupied.

```bash
journalctl -b -u greetd.service --no-pager -n 50
journalctl --user -b -p warning --no-pager -n 60
```

If you set up greetd in this guide and need to stop it, save work in every graphical session first. This can end those sessions.

```bash
sudo systemctl disable --now greetd.service
```

Check `/etc/greetd/config.toml` and restore the last working Lua file from your backup. Once no graphical session is running, try `uwsm start -- hyprland.desktop` from the console. If it works, end the test session, enable `greetd.service` again and reboot.

| Symptom | Next check |
| --- | --- |
| Wallpaper but no terminal | Confirm `command -v ghostty`, the `local terminal` value and the key binding in `~/.config/hypr/hyprland.lua` |
| Apps repeatedly ask for saved passwords | [Check that GNOME Keyring unlocked at login](02-desktop.md#check-the-login-keyring) before saving credentials again. |
| No bar or launcher | Run `qs ipc show`. If there is no instance, run `quickshell` in Ghostty and read the first QML error. Check `~/.config/quickshell/shell.qml`. |
| Screen sharing fails | Check `systemctl --user status xdg-desktop-portal.service xdg-desktop-portal-hyprland.service` after requesting a share. Sign out and back in after package changes. |
| Silent audio | Check `systemctl --user status pipewire.socket pipewire-pulse.socket wireplumber.service` and pick a working profile in `pavucontrol` |
| Login works until an extension loads | Remove its autostart line from your own configuration, log in again, then check the extension's version |

## If a system update breaks boot

On a normal boot after an update, open **Snapshots** in Limine and choose a known-good entry from before the change. Booting a snapshot gives you a chance to test it. A **permanent restore** is a separate operation that can discard newer system changes. Back up important files and follow the [CachyOS restore instructions](https://wiki.cachyos.org/configuration/btrfs_snapshots/) for your bootloader before confirming anything.

A root rollback normally leaves the separate home subvolume untouched. For a bad change under `~/.config`, use the backup of that file. If the boot menu itself is missing, use the live USB and the [CachyOS recovery guide](https://wiki.cachyos.org/cachyos_basic/faq/).

## Asking for help online

Share the step you reached, the relevant package versions and the smallest error excerpt that reproduces the problem. Remove account names, hostnames, device serials, UUIDs, IP and MAC addresses, tokens, personal paths and unrelated logs. Check screenshots for notifications and other windows.

[Guide home](../README.md) · [Hibernation](hibernate.md) · [Gaming](gaming.md) · [Apps](apps.md) · [Storage](storage.md)

[Guide home](../README.md) · Optional

# Read an existing disk or share a folder

The two recipes here are independent. Use the first for a disk already holding files. Use the second only if you want other devices on a trusted network to connect to this machine.

## Mount an existing NTFS partition on demand

Reconnect any backup disk **after installation**. If the files are irreplaceable, keep a second verified backup. Never format a partition to make it show up in a file manager.

For occasional access, opening the volume in Files may be enough. For the same path every time, I use a systemd automount. This example starts **read-only** and limits access to the chosen user.

```bash
lsblk -o NAME,TYPE,SIZE,MODEL,FSTYPE,UUID,MOUNTPOINTS
id -u
id -g
grep -w ntfs /proc/filesystems
```

1. Identify the disk by model and capacity, then locate the **partition** with the intended NTFS filesystem. Record its UUID privately. Confirm it's cleanly shut down and unmounted, including on any Windows installation that uses it.
2. This example uses the [in-kernel ntfs driver](https://docs.kernel.org/filesystems/ntfs.html). If `ntfs` isn't listed, check which driver your kernel provides before proceeding.
3. Check `/etc/fstab` for an existing entry. Save a backup. Choose an unused, empty mount point. For this example, create it with `sudo mkdir -p /mnt/archive`.
4. Add the following **single line** to `/etc/fstab`. Substitute `VOLUME_UUID`, `USER_ID` and `GROUP_ID` with the partition UUID and numeric IDs from above.

```fstab
UUID=VOLUME_UUID /mnt/archive ntfs ro,nosuid,nodev,noexec,nofail,x-systemd.automount,uid=USER_ID,gid=GROUP_ID,dmask=0077,fmask=0177 0 0
```

`nofail` lets boot proceed without the disk. [x-systemd.automount](https://man.archlinux.org/man/systemd.mount.5.en) mounts it on first access. Run `sudo findmnt --verify --verbose` and correct any errors before reloading.

```bash
sudo systemctl daemon-reload
sudo systemctl start mnt-archive.automount
ls /mnt/archive
findmnt --mountpoint /mnt/archive -o TARGET,FSTYPE,OPTIONS
```

The unit name corresponds to `/mnt/archive`. Confirm the mounted filesystem shows `ro` and the expected files. If the disk is dirty or hibernated, stop and resolve that in the originating OS. Avoid forced mounts.

## Access a share from CachyOS

If the files are on another computer, install `gvfs-smb`, reopen Files, go to **Other Locations** and enter the server's `smb://` address. This only needs a client.

## Offer a dedicated folder to macOS

This example is for a new, standalone [Samba server](https://wiki.archlinux.org/title/Samba) on a trusted LAN. It serves one folder read-only to one authenticated account. Skip it on public networks or if you're already managing a Samba server.

### Prepare the share

```bash
sudo pacman -S --needed samba
mkdir -m 700 ~/Shared
id -un
printf '%s\n' "$HOME/Shared"
sudo ufw status verbose
```

Use a new, empty folder. If `~/Shared` already exists, inspect it and choose a different folder if needed. Place one harmless test file inside. Check your firewall **before** starting any service. The following assumes UFW is active, denies unsolicited incoming traffic and has no broad SMB allowance. If you use another firewall, set the equivalent limits there first.

Inspect `/etc/samba/smb.conf` if present. For a new server, use these settings there, replacing `SHARE_PATH` with the printed absolute directory and `LOGIN_NAME` with your Linux username. Use a directory path without spaces for this example.

```ini
[global]
    server role = standalone server
    security = user
    map to guest = never
    server min protocol = SMB2
    smb ports = 445
    vfs objects = fruit streams_xattr

[shared]
    path = SHARE_PATH
    valid users = LOGIN_NAME
    guest ok = no
    read only = yes
```

The [fruit module](https://www.samba.org/samba/docs/current/man-html/vfs_fruit.8.html) handles macOS metadata. Validate the configuration with `testparm -s`. Check that only the intended folder is shared. Set a separate Samba password with `sudo smbpasswd -a "$USER"`.

### Restrict access and connect

Replace `CLIENT_IP` with just the trusted Mac's current LAN address in this [UFW rule](https://man.archlinux.org/man/ufw.8.en). Check the resulting rule before starting Samba. Keep port 445 off the public internet.

```bash
sudo ufw allow from CLIENT_IP to any port 445 proto tcp
sudo ufw status numbered
```

```bash
sudo systemctl enable --now smb.service
systemctl is-active smb.service
```

In Finder press **Command + K**, enter `smb://SERVER_IP/shared` using the CachyOS machine's LAN address and choose **Registered User**. Use the Linux username and the Samba password you set. Verify you can open the test file and that creating files fails. Connecting by address works without changing mDNS or Avahi.

When you're done sharing, stop the service with `sudo systemctl disable --now smb.service` and remove the matching firewall rule with `sudo ufw delete allow from CLIENT_IP to any port 445 proto tcp`, using the same client address.

[Guide home](../README.md) · [Apps and containers](apps.md)

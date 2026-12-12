[Guide home](../README.md) · Optional

# Use zswap and hibernate to disk

The default **zram** device stores compressed pages in RAM. It disappears when you power off. **zswap** is a compressed cache in front of real swap. I use it with a dedicated disk partition so the system can write a hibernation image and resume later.

If you just want your desktop working, keep the distro defaults. Hibernation needs persistent swap. Switching to zswap is a separate preference.

> [!WARNING]
> This recipe assumes **Limine, mkinitcpio and one active, unencrypted disk swap partition** created during installation. A hibernation image may contain passwords and other private data. For encrypted storage, a swap file, multiple disk swap targets or another bootloader, follow the [Arch hibernation guide](https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate) for your layout.

## 1. Check the current boot

Keep a live USB ready. Save copies of every file you change and record the original kernel arguments somewhere available offline.

```bash
swapon --show
lsblk -o NAME,TYPE,SIZE,FSTYPE,UUID,MOUNTPOINTS
cat /sys/power/state
findmnt --mountpoint /boot
df -h /boot
ls /sys/kernel/mm
```

- Find the row with type `part` and filesystem `swap`. Match it to the active **disk** swap in `swapon` and copy its filesystem UUID privately. Ignore `zram` rows. Check that the partition also has a persistent swap entry in `/etc/fstab`.
- Confirm `disk` is available in `/sys/power/state` and `/boot` is mounted with free space. The swap partition must have room for the image **after** existing swap use.
- If the only swap device is zram, stop. This page doesn't repartition a running system. If you see `xswap` under `/sys/kernel/mm`, check your version of `cachyos-settings` first. It can use a separate generator.

## 2. Set up resume and compression

Inspect the initramfs settings and Limine defaults.

```bash
grep -E '^(HOOKS|MODULES)' /etc/mkinitcpio.conf /etc/mkinitcpio.conf.d/*.conf
grep 'KERNEL_CMDLINE' /etc/default/limine
```

On a **systemd** initramfs, the systemd hook already includes [resume support](https://man.archlinux.org/man/systemd-hibernate-resume-generator.8.en). Leave an existing `resume` hook in place. On a **BusyBox** initramfs, ensure `resume` follows `udev`, `block` and the hooks needed to make the swap device available. Preserve driver and snapshot hooks, including any package-managed drop-ins.

Edit `/etc/default/limine`. In the existing `KERNEL_CMDLINE[default]` string, **merge** the following arguments, keeping your root UUID, subvolume, other flags and quoting intact. Replace `YOUR_SWAP_UUID` with the disk swap UUID. Replace conflicting arguments such as `zswap.enabled=0` and any old `resume=` entry so each option appears once.

```text
systemd.zram=0 zswap.enabled=1 zswap.shrinker_enabled=1 zswap.compressor=zstd zswap.max_pool_percent=25 resume=UUID=YOUR_SWAP_UUID
```

[systemd.zram=0](https://man.archlinux.org/man/zram-generator.conf.5.en) disables the generator's zram devices at boot. On this setup the CachyOS `30-zram.rules` rule changes swappiness and disables zswap only when `zram0` initializes. Check the result after reboot before considering any local rule overrides.

I use [zswap](https://docs.kernel.org/admin-guide/mm/zswap.html) with zstd and a pool limit of 25% of RAM. The pool grows as needed. For this setup I set the following in `/etc/sysctl.d/99-zswap.conf` after checking for existing `vm.swappiness` settings.

```ini
vm.swappiness = 60
```

## 3. Check NVIDIA video memory storage if applicable

Skip this section for other GPUs. The [NVIDIA 620 open kernel modules](https://download.nvidia.com/XFree86/Linux-x86_64/620.85.02/README/powermanagement.html) handle video memory preservation automatically. Check the documentation for your driver version before changing earlier releases or enabling suspend services.

```bash
grep -E 'UseKernelSuspendNotifiers|PreserveVideoMemory|TemporaryFilePath' /proc/driver/nvidia/params
nvidia-smi --query-gpu=memory.total --format=csv
findmnt -T /var/tmp
df -h /var/tmp
```

A RAM-backed temporary directory can run out of space. I use disk-backed `/var/tmp` on Btrfs. The filesystem must support unnamed temporary files. NVIDIA recommends starting with free space equal to the sum of all GPUs' video memory plus 5%. This is separate from the space needed in swap.

Inspect `/usr/lib/modprobe.d/` and `/etc/modprobe.d/` for existing NVIDIA options. If you need to redirect the backing files, set this once in `/etc/modprobe.d/nvidia-power.conf`.

```text
options nvidia NVreg_TemporaryFilePath=/var/tmp
```

## 4. Set the delay and rebuild

I use a 30-minute delay between suspend and hibernation. Create the directory with `sudo mkdir -p /etc/systemd/sleep.conf.d` if needed. In `/etc/systemd/sleep.conf.d/hibernate.conf` use the following settings.

```ini
[Sleep]
HibernateDelaySec=30min
```

This affects [suspend-then-hibernate](https://man.archlinux.org/man/systemd-sleep.conf.5.en). Ordinary suspend stays in RAM. A low battery may trigger hibernation sooner.

Rebuild the boot images and managed entries with the [CachyOS Limine helper](https://wiki.cachyos.org/configuration/boot_manager_configuration/#limine).

```bash
sudo limine-mkinitcpio
```

**Stop on errors.** Before rebooting, inspect the normal entry in `/boot/limine.conf`. Check that `root=` still describes the root filesystem and `resume=` points to disk swap. Correct any mistakes in `/etc/default/limine` and rebuild. Keep the boot menu accessible while testing.

## 5. Reboot and test in stages

After a normal reboot, check the running system.

```bash
swapon --show
cat /proc/cmdline
cat /sys/module/zswap/parameters/{enabled,shrinker_enabled,compressor,max_pool_percent}
sysctl vm.swappiness
```

Expect disk swap without a zram row, the correct `resume=` argument, then `Y`, `Y`, `zstd`, `25` and swappiness `60`. If you changed NVIDIA's path, check `TemporaryFilePath` in the driver parameters again.

1. Save your work, close sensitive apps and confirm the screen locker works. Leave a terminal open with a recognizable line of text.
2. Run `systemctl hibernate`. Wait for power-off, then start the computer with **the same OS and kernel**. Never mount a hibernated system's filesystems from another boot.
3. Check that you return to a **locked** screen before leaving the machine unattended. Unlock and confirm that the same terminal is still open and that displays and audio work. A fresh login with no previous session means resume failed.
4. Only after direct resume succeeds, test `systemctl suspend-then-hibernate`. Leave it suspended past your configured delay and check that it powers down and restores the same session.
5. If both work, you can restore the Quickshell suspend actions. For automatic sleep after 15 minutes of inactivity, add a separate `listener` in `~/.config/hypr/hypridle.conf` with `timeout = 900` and `on-timeout = systemctl suspend-then-hibernate`. Restart the session and test again.

**If resume fails**, check the current and previous boot with `journalctl -b -k` and `journalctl -b -1 -k`. Look for resume, swap, power management and GPU errors. Recheck the swap UUID, free space and active initramfs hooks. On NVIDIA, inspect early module loading if you see a device quiesce error. Avoid clearing the entire `MODULES` array. To undo the experiment, restore the settings you changed, rebuild with `sudo limine-mkinitcpio` and reboot after a successful rebuild.

[Guide home](../README.md) · [Desktop checks and recovery](04-checks.md)

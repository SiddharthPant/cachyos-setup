[Guide home](../README.md) · Optional

# Steam, Proton and performance profiles

Start with a game you know well. Run it once with the default settings so you have a baseline for comparing the wrapper, the overlay and any scheduler changes.

## Install Steam and the CachyOS gaming packages

On an updated CachyOS installation, run the following. If pacman offers several graphics providers, choose the ones matching your GPU, including the 32-bit libraries.

```bash
sudo pacman -S --needed cachyos-gaming-meta steam mangohud lib32-mangohud gamescope
```

Open Steam as your own user. Let it update, sign in and install a game. For a Windows game, open **Properties → Compatibility**. To try the CachyOS build, select the versioned **Proton-CachyOS** entry with the Steam Linux Runtime. Restart Steam if you just installed a compatibility tool and it isn't listed.

For troubleshooting, check which parts of the CachyOS stack are present.

```bash
sysctl vm.max_map_count
ls -l /dev/ntsync
systemctl is-active ananicy-cpp.service
systemctl is-active power-profiles-daemon.service
powerprofilesctl list
command -v game-performance
```

The first two checks show the memory mapping limit and whether the kernel exposes the ntsync device. If you skipped power profiles during installation and have no other power manager, install `power-profiles-daemon` and run `sudo systemctl enable --now power-profiles-daemon.service`. If a game doesn't launch, clear its launch options and consult the [CachyOS gaming guide](https://wiki.cachyos.org/configuration/gaming/) before changing kernel settings.

## Add the overlay and power wrapper

If `game-performance` is available and `powerprofilesctl list` includes a performance profile, open the game's **Properties → General → Launch Options**. Put this line in Steam.

```text
mangohud game-performance %command%
```

MangoHud displays performance data. The CachyOS wrapper switches the power profile for the game and restores it on exit. For just the overlay, use `mangohud %command%`. Leave the field blank to return to the default. Avoid combining GameMode with the distro's `ananicy-cpp` service.

## Optional experiment with sched-ext

My **AMD Ryzen 7 5800X3D** has [96 MB of L3 cache thanks to AMD 3D V-Cache](https://www.amd.com/en/products/processors/desktops/ryzen/5000-series/amd-ryzen-7-5800x3d.html). Games that reuse the same data can keep more of it close to the cores and spend less time waiting for RAM.

I use [`scx_lavd`](https://github.com/sched-ext/scx/tree/v1.1.5/scheds/rust/scx_lavd) in **Auto** mode because it helps with frame pacing in the games I play. LAVD gives priority to tasks that are sensitive to delays. It can help on CPUs without 3D V-Cache too.

**Which X3D tweaks apply?** On a dual-chiplet CPU like the Ryzen 9 7950X3D, the [AMD 3D V-Cache Optimizer](https://wiki.cachyos.org/configuration/general_system_tweaks/#amd-3d-v-cache-optimizer) can favor the chiplet with extra cache for games that benefit from it. I skip that tweak because all eight of my cores sit on one chiplet (CCD) and share the same L3 cache.

**Unsure which scheduler to use? Skip the commands below.** If you're choosing a kernel for gaming, I'd go with [BORE (`linux-cachyos-bore`)](https://wiki.cachyos.org/features/kernel/#variants) as a safe option and leave sched-ext off. If you followed this guide, you can keep the kernel you already have. The [`linux-cachyos` build I installed](https://github.com/CachyOS/linux-cachyos/blob/a69c6f05e8319899f9efd09dc3adcfbb7f213355/linux-cachyos/PKGBUILD#L191) uses EEVDF by default.

To see whether LAVD helps on **your hardware**, play the same scene with the same settings before and after enabling it. Compare frame times and 1% lows, and check how responsive the desktop feels. I'd only keep it if the improvement is repeatable.

### Try LAVD in Auto mode

The [base install](01-install.md#what-calamares-installs) brought in `scx-scheds` and `scx-tools` through CachyOS Kernel Manager. Check that both are present before configuring the loader.

```bash
pacman -Q scx-scheds scx-tools
systemctl is-enabled scx.service scx_loader.service
systemctl is-active scx.service scx_loader.service
cat /usr/share/scx_loader/config.toml
```

An inactive or disabled service is expected before setup. If `scx.service` already manages a scheduler, skip this recipe. Run only one scheduler manager.

Check `/etc/scx_loader/config.toml` first, then `/etc/scx_loader.toml`. Use the existing configuration with the highest priority. **Only if neither exists**, copy the template.

```bash
sudo mkdir -p /etc/scx_loader
sudo cp --update=none /usr/share/scx_loader/config.toml /etc/scx_loader/config.toml
```

Set the two top-level keys in the selected file, above any scheduler sections.

```toml
default_sched = "scx_lavd"
default_mode = "Auto"
```

Start the loader. If it was already running, restart it with `sudo systemctl restart scx_loader.service` to read your changes.

```bash
sudo systemctl enable --now scx_loader.service
scxctl get
powerprofilesctl get
```

Expect Lavd in Auto mode. Use `sudo scxctl stop` to compare with the kernel scheduler for this session. If you enabled the loader only for this test, `sudo systemctl disable --now scx_loader.service` stops it and removes its boot-time enablement. Restore any earlier config you changed.

[CachyOS settings](https://wiki.cachyos.org/features/cachyos_settings/) · [Scheduler configuration](https://wiki.cachyos.org/configuration/sched-ext/) · [Guide home](../README.md)

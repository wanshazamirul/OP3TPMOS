# OnePlus 3T Nura / postmarketOS (OP3TPMOS)

![Device: OnePlus 3T](https://img.shields.io/badge/device-OnePlus%203T-2563eb?style=flat-square)
![Arch: aarch64](https://img.shields.io/badge/arch-aarch64-0f766e?style=flat-square)
![Base: Nura / postmarketOS](https://img.shields.io/badge/base-Nura%20%2F%20postmarketOS-7c3aed?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-111827?style=flat-square)

![OnePlus 3T build and flash flow](docs/build-flow.svg)

Build notes, device package changes and the build log for running Nura
(postmarketOS-based) on the OnePlus 3T (`oneplus-oneplus3t`), hostname
`op3t`.

The custom work is a small device-package patch (4Kn UFS rootfs sector size +
kernel cmdline). Everything else is upstream pmbootstrap/pmaports fetched from
the network, so this repo plus the links below is enough to rebuild the
flashable zip from scratch.

## Device / target

- Device: OnePlus 3T (`oneplus-oneplus3t`), aarch64, Qualcomm MSM8996Pro
- Panel / kernel: `s6e3fa5` (Samsung S6E3FA5)
- Kernel cmdline: `pcie_aspm=off pci=nomsi`
- Rootfs image sector size: `4096` (4Kn UFS nested partition table)
- UI: `postmarketos-ui-console`
- User: `user` (use your own), hostname: `op3t` (use your own), timezone: `Asia/Kuala_Lumpur`, SSH keys on
- pmbootstrap: `3.13.0`
- pmaports channel: `v25.12`
- Flash method: TWRP Android recovery zip, installed to `userdata`

## Status

| Area | Status | Notes |
|---|---|---|
| Boot | Working | Console image boots from `userdata` after TWRP recovery-zip install |
| Storage | Working | 4Kn UFS rootfs patch included (`deviceinfo_rootfs_image_sector_size="4096"`) |
| Panel / kernel | Working | `s6e3fa5` kernel with `pcie_aspm=off pci=nomsi` |
| Headless use | Working | Console UI, SSH keys enabled; suitable for headless/container workloads |
| Upstream device support | Mostly working | WiFi, touch, USB, Bluetooth and OTG work; display and 3D acceleration are partial, see the [device wiki](https://wiki.postmarketos.org/wiki/OnePlus_3T_(oneplus-oneplus3t)) |

## What is in this repo, and what is not

Included (small, custom or useful for audit):

| Path | Contents |
|---|---|
| `pmaports/device/testing/device-oneplus-oneplus3t/` | Full modified device package (`APKBUILD`, `deviceinfo`, `phoc.ini`, `modules-initfs.*`, `10-local-powersave.rules`, `gpu-nobin.sh`, post-install script) |
| `pmaports/device/testing/firmware-oneplus-oneplus3t/` | Firmware package recipe (`APKBUILD`, `board-2.json`, `20-adreno-gpu-firmware.files`) |
| `patches-4kn-ufs.patch` | Exact diff against upstream pmaports `v25.12` |
| `config/pmbootstrap_v3.cfg` | Config used for the build (device, kernel, channel, user, hostname) |
| `config/workdir.cfg` | pmbootstrap workdir metadata (chroot channels/dates) |
| `logs/README.md` | Note: full log omitted from public repo (contains local paths/usernames) |
| `docs/build-flow.svg` | Build pipeline and artifacts diagram |
| `LICENSE` | MIT license for repo docs/scripts/config |

Not in git (big or fetched automatically):

| Artifact | Size | Where to get it |
|---|---:|---|
| pmbootstrap source | small | https://gitlab.nura.eco/nura/pmbootstrap (tag `3.13.0`: https://gitlab.nura.eco/nura/pmbootstrap/-/tags/3.13.0) |
| pmaports `v25.12` tree | large shallow clone | https://gitlab.nura.eco/nura/pmaports (mirror: https://gitlab.postmarketos.org/postmarketOS/pmaports, branch `v25.12`) |
| Device wiki page | - | https://wiki.postmarketos.org/wiki/OnePlus_3T_(oneplus-oneplus3t) |
| pmbootstrap install docs | - | https://wiki.postmarketos.org/wiki/Pmbootstrap/Installation |
| TWRP recovery for OnePlus 3/3T | ~30 MB | https://twrp.me/oneplus/oneplusthree.html |
| Recovery zip flashing instructions | - | https://nura.eco/recoveryzip |
| OnePlus 3T proprietary firmware blobs | downloaded by APKBUILD | `firmware-oneplus-oneplus3t` fetches `NON-HLOS.bin` from https://gitlab.com/DrGit/firmware-oneplus3 and GPU blob from https://github.com/TheMuppets/proprietary_vendor_oneplus |
| Built flashable zips (`pmos-oneplus-oneplus3t*.zip`) | ~507-550 MB each | Not committed. Rebuild with pmbootstrap, or keep your own backup copy outside git |
| pmbootstrap chroots/caches | ~5-6 GB during build | Created automatically under `~/.local/var/pmbootstrap`; safe to delete after building (`pmbootstrap shutdown` then remove) |

Checksums of the archived zips (if you kept a copy):

```text
0593afeb551240b66b0e885bfa2117e826d9d3c9ef7e7018a9836a3966bcf122  pmos-oneplus-oneplus3t.zip        (507 MB)
80138d66c34c1b51073951792e30c3df3d3b2bc479fe53b7d76774c729bab57f  pmos-oneplus-oneplus3t-v2512.zip (550 MB)
```

## Changes from upstream pmaports

`patches-4kn-ufs.patch` contains the only custom device changes:

- `device/testing/device-oneplus-oneplus3t/deviceinfo`:
  - `deviceinfo_rootfs_image_sector_size="4096"` for the 4Kn UFS nested
    partition table (without this the rootfs image/partition can fail on
    this device)
  - `deviceinfo_kernel_cmdline="pcie_aspm=off pci=nomsi"`
- `device/testing/device-oneplus-oneplus3t/APKBUILD`: updated `deviceinfo`
  sha512 checksum

Alternatively copy the full `pmaports/device/testing/` directories from this
repo over the pmaports checkout instead of applying the patch.

## Host requirements

From the pmbootstrap README (Linux host only, no WSL):

- Linux host (x86_64, aarch64 or armv7) with Python 3.10+, OpenSSL, `git` 2.46+,
  `kpartx` (multipath-tools), `losetup` with `--json` support, `ps`, `tar`
- ~10-15 GB free disk (chroots + caches + rootfs + zip)
- `/tmp` mounted with `exec` (otherwise set `TMPDIR` to a directory with exec)
- Internet access to GitLab/GitHub and the Nura/postmarketOS binary repos

## 1. Install pmbootstrap 3.13.0

```sh
git clone https://gitlab.nura.eco/nura/pmbootstrap.git
cd pmbootstrap
git checkout 3.13.0
mkdir -p ~/.local/bin
ln -sf "$PWD/pmbootstrap.py" ~/.local/bin/pmbootstrap
export PATH="$HOME/.local/bin:$PATH"
pmbootstrap --version   # expect: 3.13.0
```

(Other install methods: https://wiki.postmarketos.org/wiki/Pmbootstrap/Installation.
`pip install .` or `uv tool install` also work.)

## 2. Initialize pmbootstrap and pmaports

```sh
pmbootstrap init --shallow-initial-clone
```

Use these answers (reference values also live in `config/pmbootstrap_v3.cfg`):

- Work path: default (`~/.local/var/pmbootstrap`)
- pmaports path: default (shallow clone)
- Channel: `v25.12`
- Vendor / device: OnePlus / `oneplus-oneplus3t` (listed as `oneplus3t` in the
  device menu; package is `device-oneplus-oneplus3t`)
- Kernel: `s6e3fa5` (check your panel with `cat /proc/cmdline` in TWRP if
  unsure; other panel is `s6e3fa3`)
- UI: `console` (`postmarketos-ui-console`)
- Username: `user` (pick any)
- Hostname: `op3t` (pick any)
- Timezone: `Asia/Kuala_Lumpur`
- SSH keys: enabled
- Build outdated packages during install: `n`

If you already have a config, you can edit
`~/.config/pmbootstrap_v3.cfg` instead; the values above match
`config/pmbootstrap_v3.cfg` in this repo. The local pmaports checkout is at
`~/.local/var/pmbootstrap/cache_git/pmaports` (branch `v25.12`).

## 3. Apply the OnePlus 3T patch

```sh
cd ~/.local/var/pmbootstrap/cache_git/pmaports
git apply /path/to/OP3TPMOS/patches-4kn-ufs.patch
```

Or copy the modified package directories:

```sh
cp -a /path/to/OP3TPMOS/pmaports/device/testing/device-oneplus-oneplus3t device/testing/
cp -a /path/to/OP3TPMOS/pmaports/device/testing/firmware-oneplus-oneplus3t device/testing/
```

If you copied files manually, refresh the package checksum (the patch already
contains the updated checksum for `deviceinfo`):

```sh
pmbootstrap checksum device-oneplus-oneplus3t
```

## 4. Build the device package

```sh
pmbootstrap build --force device-oneplus-oneplus3t
```

This builds `device-oneplus-oneplus3t` (including the `s6e3fa5` and `s6e3fa3`
kernel subpackages, nonfree firmware meta-packages and config files).

If the binary repo does not provide `firmware-oneplus-oneplus3t`, build it too
(needs network; its APKBUILD downloads the proprietary blobs linked above):

```sh
pmbootstrap build --force firmware-oneplus-oneplus3t
```

## 5. Create the TWRP-flashable recovery zip

```sh
pmbootstrap install \
  --android-recovery-zip \
  --recovery-install-partition userdata \
  --password '<device login password>'
```

This creates `pmos-oneplus-oneplus3t.zip` inside the buildroot:

```text
~/.local/var/pmbootstrap/chroot_buildroot_aarch64/var/lib/postmarketos-android-recovery-installer/pmos-oneplus-oneplus3t.zip
```

Export a symlink/copy to a convenient folder:

```sh
pmbootstrap export --export-folder ./out
# ./out/pmos-oneplus-oneplus3t.zip
```

For reference, the original run ended with the recovery zip flashing note:
https://nura.eco/recoveryzip

## 6. Flash on the OnePlus 3T

The OnePlus 3T has a buggy fastboot interface, so use TWRP recovery:

1. Back up anything important from `userdata` first; installing to `userdata`
   wipes it.
2. Flash TWRP (https://twrp.me/oneplus/oneplusthree.html). With an unlocked
   bootloader you can fastboot-boot or flash it from fastboot.
3. Boot into TWRP and either:
   - push the zip and install it from TWRP:
     ```sh
     adb push out/pmos-oneplus-oneplus3t.zip /sdcard/
     ```
     then TWRP -> Install -> select the zip, or
   - from the build host if pmbootstrap knows the device:
     ```sh
     pmbootstrap flasher --method=adb sideload
     ```
4. Follow the recovery zip guide for any prompts:
   https://nura.eco/recoveryzip

After reboot, log in as the user you created on the console, or over SSH
(`ssh user@op3t` if your network resolves the hostname, or use the device IP).

## Notes and gotchas

- The 4Kn UFS setting and `pcie_aspm=off pci=nomsi` cmdline are required for
  this device setup; do not drop them from `deviceinfo`.
- Panel/kernel mismatch causes a black screen: `s6e3fa5` was used here; check
  TWRP's `/proc/cmdline` and switch to `s6e3fa3` if your unit has the other
  panel.
- pmbootstrap version matters: this was built with `3.13.0` on pmaports
  `v25.12`; newer pmbootstrap/pmaports may change options or package layout.
- Flashing zips are build outputs, not source; keep the exported zip (or build
  again) rather than expecting it in git.

## License

Repository documentation, scripts and configs are MIT licensed (see `LICENSE`).
The files under `pmaports/` are from upstream pmaports: the device package is
MIT licensed, while the firmware package recipe fetches proprietary vendor
blobs which remain under their own terms. `pmbootstrap` and other upstream
components retain their upstream licenses.

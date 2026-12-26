# 1. Prepare

> **Beta software.** You install this at your own risk. Back up everything on the phone first: a mistake while
> partitioning (step 3) can wipe your data.

## What you need

**Phone**
- Nothing Phone (1) (Spacewar), **bootloader unlocked**.
- Android (stock Nothing OS or any custom ROM) installed on **slot a**. Windows uses slot b; your ROM on slot a is not
  touched.
- Charged to at least 60 %.

**PC**
- Windows 10 or 11 (x64), with an administrator account. The Windows image is applied from this PC.
- About 10 GB free space for the Windows image.
- A good USB cable (data, not charge-only).

**Downloads**
- This release (`woa-spacewar-<version>.zip`), extracted to a short path, e.g. `C:\woa`. It contains:

  | Folder | Contents |
  |---|---|
  | `uefi\` | `Mu-spacewar.img`, the UEFI that boots Windows (flashed to `boot_b`; debug build, shows a boot log) |
  | `firmware\` | stock `vendor_boot.img` + `dtbo.img` for slot b (needed by both OrangeFox and the UEFI) |
  | `recovery\` | OrangeFox R12 for Spacewar (`recovery.img`) |
  | `tools\` | `parted` (partitioning) and `woa-msc.sh` (shows the phone's disk to the PC) |
  | `drivers\` | the Spacewar driver pack |
  | `windows\` | files copied onto the Windows partition (setup answers, first-boot fixes, sensor configuration) |

- **Android platform-tools** (adb + fastboot), latest version:
  <https://developer.android.com/tools/releases/platform-tools>. Extract them and open a terminal in that folder
  (or add it to `PATH`). Old fastboot versions are known to fail on this phone.
- A **Windows 11 ARM64** image, version **24H2** (build 26100.4349, the one this port is tested with):
  - an ARM64 ISO from <https://arkt-7.github.io/woawin/>, or

  You need the `install.wim` or `install.esd` file from its `sources` folder.

## Before you start

- **Turn off automatic system updates in Android.** An A/B system update installs to the *other* slot, which is slot b
  — it would overwrite the Windows boot files (and switch the phone to it). If you update Android later, redo
  [step 5](05-boot-windows.md) afterwards.
- Check that fastboot sees the phone: boot to the bootloader (hold **Volume down + Power**, or
  `adb reboot bootloader` from Android), then run

  ```
  fastboot devices
  ```

  It must print a serial number followed by `fastboot`.

Next: [2. Boot OrangeFox from slot b](02-orangefox.md)

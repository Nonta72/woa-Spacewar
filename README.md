# Windows on ARM for the Nothing Phone (1)

Windows 11 ARM64 on the Nothing Phone (1) (Spacewar, Snapdragon 778G+), dual-booting with Android.
Android stays on slot a; Windows boots from slot b through a UEFI (Project Mu / Silicium).
Assisted by Claude AI!

> **Beta.** Install at your own risk and back up the phone first. Partitioning is a manual step that you do
> yourself; a mistake there can wipe your data.

## Install guide

1. [Prepare](guide/01-prepare.md): requirements and downloads
2. [Boot OrangeFox from slot b](guide/02-orangefox.md)
3. [Make room for Windows](guide/03-partitioning.md): manual partitioning (read it fully first)
4. [Install Windows from the PC](guide/04-install-windows.md)
5. [Boot Windows](guide/05-boot-windows.md)
6. [Switching between Android and Windows](guide/06-switching.md)
7. [Status, known issues, troubleshooting](guide/07-status.md)

## What works

Display (120 Hz), GPU, touch, Wi-Fi, Bluetooth, speakers, microphones, sensors, vibration, battery and charging.
Not yet: cellular, GPS, NFC, cameras. Details in [Status](guide/07-status.md).

## Credits

- [Project Silicium / Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium): the UEFI
- [n00b69/woa-lisa](https://github.com/n00b69/woa-lisa) and the Xiaomi lisa WOA drivers (same SoC family), including
  AistopGit's work
- OrangeFox Recovery
- The userdata-shrink method from
  [How to dualboot postmarketOS & Android](https://xdaforums.com/t/guide-how-to-dualboot-postmarketos-android.4768181/)

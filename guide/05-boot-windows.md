# 5. Boot Windows

Replace OrangeFox on `boot_b` with the UEFI. Keep the stock `vendor_boot_b` and `dtbo_b` from step 2: the UEFI needs
them too.

```
adb reboot bootloader
fastboot erase boot_b
fastboot flash boot_b uefi\Mu-spacewar.img
fastboot set_active b
fastboot reboot
```

Erase `boot_b` before flashing: the UEFI image is much smaller than the partition, and leftovers of OrangeFox at the
end of it can stop the phone from booting slot b.

## First boot

- The UEFI is a debug build: it prints a boot log on screen for a few seconds before Windows starts. That is normal.
  If the phone ever hangs before Windows, take a photo of the last lines for your bug report.
- Windows finishes its setup by itself (it may restart once or twice). The first boot takes several minutes.
- You land on the desktop, signed in with the account from `unattend.xml` (by default **User**, no password).
- At the end of setup the first-boot fixes run. They:
  - mark slot b as "booted successfully" at every startup (task **WoaSlotOk**). Without this the bootloader gives up
    on slot b after a few boots and starts Android instead;
  - install the vibration driver and the haptics service;
  - turn on both microphones (audio codec settings);
  - trust the test certificate the drivers are signed with;
  - turn off hibernation (saves several GB) and keep small crash dumps for bug reports.

  Anything that cannot be applied yet is retried at the next startup (task **WoaFirstBoot**, which removes itself
  once everything is in). If the vibration or the microphones do not work after the first boot, restart once.

If the phone shows Android (or another slot a system) instead, the bootloader gave up on slot b. Boot back to the
bootloader and check:

```
fastboot getvar current-slot
fastboot getvar slot-unbootable:b
```

Then see [Troubleshooting](07-status.md#troubleshooting).

## Optional: WoaShell

WoaShell is a phone-style shell (status bar, home screen, app drawer, quick settings) made for this port. Download it
from the release page and run `WoaShell.exe`; see its README.

Next: [6. Switching between Android and Windows](06-switching.md)

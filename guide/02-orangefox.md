# 2. Boot OrangeFox from slot b

OrangeFox runs from slot b, together with the stock `vendor_boot` and `dtbo` shipped in this release. That way it starts
no matter which ROM you have on slot a, and your slot a stays untouched.

With the phone in the bootloader (`fastboot devices` shows it), run from the release folder:

```
fastboot flash vendor_boot_b firmware\vendor_boot.img
fastboot flash dtbo_b firmware\dtbo.img
fastboot flash boot_b recovery\recovery.img
fastboot set_active b
fastboot reboot recovery
```

Each command must end with `OKAY`. The phone boots into OrangeFox.

**Touch does not work** in OrangeFox started this way (its touch driver is loaded from Android's slot b system, which
does not exist). That is expected: everything from here is done over adb from the PC.

If OrangeFox asks for a password or pattern to decrypt data, you cannot answer it without touch; leave it. Data stays
encrypted and unmounted, which is fine for the next steps.

Check that adb sees the recovery:

```
adb devices
```

It must print the serial number followed by `recovery`.

Next: [3. Make room for Windows](03-partitioning.md)

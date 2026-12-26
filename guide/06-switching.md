# 6. Switching between Android and Windows

Android lives on slot a, Windows boots from slot b. You switch by changing the active slot in the bootloader.

**Windows → Android**

Turn off Windows. Once the phone is off, hold **Volume down + Power** until the bootloader appears, then:

```
fastboot set_active a
fastboot reboot
```

**Android → Windows**

Use Boot Control apk (needs root) or use a PC with these commands :

```
adb reboot bootloader
fastboot set_active b
fastboot reboot
```

## Updating the UEFI

Flash a new `Mu-spacewar.img` the same way as in step 5 (`fastboot erase boot_b` first, then `fastboot flash boot_b`).

## After an Android system update

An A/B update writes to slot b and breaks the Windows boot. Redo [step 5](05-boot-windows.md) (and, if slot b
no longer starts at all, flash `firmware\vendor_boot.img` and `firmware\dtbo.img` to slot b again, as in step 2).
Your Windows installation itself is not affected.

## Removing Windows

1. Boot OrangeFox from slot b (step 2).
2. In parted (step 3.1), remove `win` and `esp` and grow userdata back to its old end (OLD_END from step 3.2):

   ```
   unit B
   print free
   rm 12
   rm 11
   resizepart 10 249384906751B
   print free
   quit
   ```

   Use your own partition numbers and OLD_END.
3. `fastboot set_active a` and reboot to Android.

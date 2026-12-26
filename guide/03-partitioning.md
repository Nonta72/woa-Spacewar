# 3. Make room for Windows (manual partitioning in OrangeFox)

> **Read this whole page before typing anything.** You are editing the partition table of the phone's main disk.
> A typo here can wipe your data or stop Android from booting. You do this step yourself and you are responsible
> for it. **Back up everything on the phone first.**
>
> Based on the userdata-shrink method of [How to dualboot postmarketOS & Android](https://xdaforums.com/t/guide-how-to-dualboot-postmarketos-android.4768181/).

What happens: the end of `userdata` (Android's data partition) is cut off, and two new partitions are made in that space:

| Name | Size | Used for |
|---|---|---|
| `esp` | 512 MiB | the Windows boot files (FAT32) |
| `win` | what you choose (at least 32 GB, 64 GB+ recommended) | Windows itself (NTFS, formatted later from the PC) |

**Before you start**
- OrangeFox is running from slot b ([step 2](02-orangefox.md)) and `adb devices` lists the phone as `recovery`.
  Touch does not work in this mode; everything is done over adb.
- The data you keep on the phone must fit in the smaller userdata. Check Android's storage settings
  (used space must be well below the new userdata size).
- This release is extracted on your PC: `tools\parted` goes to the phone, `tools\partition-calc.bat` does the calculations.
  (run the adb commands below from the release folder).

## 3.1 Start parted

```
adb push tools/parted /tmp/
adb shell chmod 755 /tmp/parted
adb shell
/tmp/parted /dev/block/sda
```

You are now at the `(parted)` prompt. The commands below are typed there.

## 3.2 Write down your userdata values

```
unit B
print free
```
Check the header: `Sector size (logical/physical): 4096B/4096B`. Find the line named `userdata` (normally **number 10**,
the last partition) and write down (or copy somewhere) three values: its **Number**, **Start** and **End** (in bytes).
I would also recommend copying the whole output to somewhere safe (i.e OneDrive).

On the 256 GB version with the stock layout, it looks like this:

```
10      6495043584B    249384906751B  242889863168B               userdata
        249384906752B  249384919039B  12288B         Free Space
```

Here Number is `10`, Start is `6495043584` and End is `249384906751`. The small `Free Space` line after it is reserved
space at the end of the disk: leave it alone. Nothing you create may go past the userdata End.

## 3.3 Get your commands from the calculator

Leave parted open. On the PC, double-click **`tools\partition-calc.bat`** in the release folder. It opens its own
window, only does calculations and touches nothing on the phone. It asks for:

1. the userdata Number,
2. the userdata Start,
3. the userdata End (you can paste it with or without the `B`),
4. the size you want for Windows in GB (at least 32, 64 or more recommended).

It then shows how much space Android keeps and prints the exact commands for your phone. If a value looks wrong
(not in bytes, or too little space left for Android) it says STOP and asks again.

For my phone with 64 GB for Windows it prints these:

```
Android keeps 161.7 GB, Windows gets 64 GB.
Type these commands in parted, one by one, in this order:

    resizepart 10 171782MiB
    unit B
    mkpart esp fat32 180127531008B 180664401919B
    set 11 esp on
    name 11 esp
    mkpart win ntfs 180664401920B 249384906751B
    name 12 win
    print free
```

**Keep the calculator window open until the end of step 3.4.** Check that the data you keep on the phone fits in the
"Android keeps" size.

## 3.4 Shrink userdata and create esp + win

Back in the `(parted)` prompt, copy-paste the commands **from your calculator window**, one by one, in the same order.
Answer **Yes** when parted warns that shrinking can cause data loss, and **Ignore** if it says it could not inform
the kernel (userdata is in use; that is expected).

- If you decide to type manually, type the numbers exactly as printed, including the `B` and `MiB`. Do not round them or switch to GB/MB:
  parted treats those units as approximate and can place partitions on top of each other or past the end of the disk.
- The calculator expects the new partitions to get the next numbers after userdata (`11` and `12` on a stock
  layout). If `print` shows other numbers for `esp` or `win`, use those in the `set` and `name` lines.

The final `print free` must look like this (with your numbers, it may look different):

```
10      6495043584B    180126486527B  173631442944B               userdata
        180126486528B  180127531007B  1044480B       Free Space
11      180127531008B  180664401919B  536870912B                  esp              boot, esp
12      180664401920B  249384906751B  68720504832B                win              msftdata
        249384906752B  249384919039B  12288B         Free Space
```

`esp` exactly `536870912B`, `win` ending at your old userdata End, and the 12288B free space at the end unchanged.
The ~1 MB free space before `esp` is on purpose (keeps the new partitions aligned). If all matches, leave parted:

```
quit
```

## 3.5 Format the ESP

Reboot to OrangeFox once so the new partitions show up :

```
exit
adb reboot recovery
```

When `adb devices` shows `recovery` again:

```
adb shell ls -l /dev/block/by-name/esp /dev/block/by-name/win
adb shell mkfs.fat -F 32 -S 4096 -s 1 -n ESP /dev/block/by-name/esp
```

Use exactly these options: the UEFI only accepts the ESP with 4096-byte sectors and one sector per cluster
(real FAT32). The `win` partition is formatted from the PC in the next step.

## If something went wrong

- Android asks to format data on its next boot: the data did not fit in the smaller userdata. Formatting fixes it
  (data is lost; that is why you made a backup).
- parted writes every command to the disk immediately: there is no "save on quit". Check with `print` after each
  step if necessary. A wrongly created **new** partition (esp/win) can be removed with `rm <number>` and made again.
  Never run `rm` on any other partition.

Next: [4. Install Windows from the PC](04-install-windows.md)

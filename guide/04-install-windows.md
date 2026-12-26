# 4. Install Windows from the PC

The phone stays in OrangeFox. Its disk is shown to the PC as a USB drive, and Windows is applied to the `win`
partition from the PC.

## 4.1 Show the phone's disk to the PC

From the release folder:

```
adb push tools\woa-msc.sh /tmp/
adb shell chmod 755 /tmp/woa-msc.sh
adb shell sh /tmp/woa-msc.sh on
```

adb disconnects for a few seconds and comes back. On the PC a new disk appears (Windows may play the USB sound).
It is called **Linux File-Stor Gadget**, about 232 GB (or 116 GB on 128 GB phones).

> Windows may offer to format a drive or say that a drive needs repair. **Always click Cancel.** The other
> partitions on this disk belong to Android.

## 4.2 Find the esp and win partitions

Open **PowerShell as administrator** on the PC and run:

```powershell
$d = (Get-Disk | Where-Object FriendlyName -like '*File-Stor*').Number
$d
$esp = Get-Partition -DiskNumber $d | Where-Object GptType -eq '{c12a7328-f81f-11d2-ba4b-00a0c93ec93b}'
$win = Get-Partition -DiskNumber $d | Where-Object GptType -eq '{ebd0a0a2-b9e5-4433-87c0-68b6b72699c7}'
$esp, $win | Format-Table PartitionNumber, Size, GptType
```

`$d` must be a single number. The table must show exactly **two** lines: the 512 MB esp (number 11 on a stock
layout) and your win partition (number 12) with the size you chose. If it shows anything else, stop and check
step 3.

## 4.3 Format win and give both partitions a letter

```powershell
$win | Format-Volume -FileSystem NTFS -NewFileSystemLabel WINSPACEWAR -Confirm:$false
$win | Set-Partition -NewDriveLetter W
$esp | Add-PartitionAccessPath -AccessPath S:
```

`W:` is now the (empty) Windows partition and `S:` the ESP. If one of these letters is already used on your PC,
pick another one and use it everywhere below.

## 4.4 Apply the Windows image

Don't forget to change "C:\path\to\install.esd" with the actual path to where you saved the ESD file downloaded previously.

Find the index of the edition you want (e.g. *Windows 11 Pro*, which is index 6 and the default in this guide/port):

```powershell
dism /Get-ImageInfo /ImageFile:C:\path\to\install.esd
```

Apply it (use `install.wim` if that is what you have; this takes 10-30 minutes):

```powershell
dism /Apply-Image /ImageFile:C:\path\to\install.wim /Index:6 /ApplyDir:W:\
```

## 4.5 Add the drivers and the setup files

From the release folder (`cd C:\woa`):

```powershell
dism /Image:W:\ /Add-Driver /Driver:drivers /Recurse /ForceUnsigned
robocopy windows W:\ /E
```

Adding the 69 driver packages takes a few minutes. It must end with `The operation completed successfully`.

`windows\` holds:
- `Windows\Panther\unattend.xml`: skips the first-run setup screens and creates one local administrator account,
  **User**, with **no password**, signed in automatically. To choose your own name or password, edit
  `W:\Windows\Panther\unattend.xml` now: the name appears twice (`<Name>` and `<Username>`), the password in both
  `<Value>` fields. Keep the account: without it setup finishes with no way to sign in.
- `Windows\Setup\Scripts\SetupComplete.cmd` and `woa\`: the first-boot fixes (see step 5).
- the sensor configuration files (`Windows\System32\drivers\DriverData\Qualcomm`).

Language and keyboard come from your Windows image. Set your time zone in Settings after the first boot.

## 4.6 Write the boot files

```powershell
bcdboot W:\Windows /s S: /f UEFI
bcdedit /store S:\EFI\Microsoft\Boot\BCD /set "{default}" testsigning on
bcdedit /store S:\EFI\Microsoft\Boot\BCD /set "{default}" nointegritychecks on
bcdedit /store S:\EFI\Microsoft\Boot\BCD /set "{default}" recoveryenabled no
```

`testsigning` is required: the Spacewar drivers are test-signed. (Windows shows "Test Mode" on the desktop.)

## 4.7 Disconnect

```powershell
$esp | Remove-PartitionAccessPath -AccessPath S:\
Write-VolumeCache -DriveLetter W
```

Then give the USB connection back to adb:

```
adb shell sh /tmp/woa-msc.sh off
```

The disk disappears from the PC and `adb devices` shows `recovery` again.

Next: [5. Boot Windows](05-boot-windows.md)

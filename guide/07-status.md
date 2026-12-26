# 7. Status, known issues, troubleshooting

## What works

| Feature | Status |
|---|---|
| Display, 120 Hz | works |
| GPU acceleration, hardware video decoding | works |
| Touchscreen | works |
| Wi-Fi | works |
| Bluetooth | works |
| Speakers | works |
| Microphones | bottom + back work; top mic not yet |
| Sensors (accelerometer, gyroscope, compass, proximity…), auto-rotation | work; light sensor not yet |
| Vibration | works |
| OTG | works | The USB Hub must be externally powered |
| Battery level, charging | works (battery drains faster than on Android) |

## What does not work (yet)

Cellular (calls, SMS, data), GPS, NFC, cameras, USB OTG power, real-time clock, light sensor, top microphone.
Not planned for now: fingerprint sensor (under-display), Glyph lights.

## Known issues

- "Test Mode" is shown on the desktop: required, the drivers are test-signed.
- Battery life is shorter than on Android.
- Beta: occasional crashes/crashdumps can happen. Please report them with what you were doing.

## Troubleshooting

**The phone boots Android (slot a) instead of Windows**
- Check the slot state in the bootloader: `fastboot getvar current-slot` and `fastboot getvar slot-unbootable:b`.
- Make sure the stock `vendor_boot_b` and `dtbo_b` from `firmware\` are flashed (step 2), then redo step 5 including
  `fastboot erase boot_b`.

**"No OS found" / the UEFI menu instead of Windows**
- The ESP was not formatted with the options from step 3.5, or `bcdboot` (step 4.6) did not run. Boot OrangeFox
  (step 2), show the disk to the PC (step 4.1), and redo the missing step.

**The PC does not see the disk in step 4.1**
- Run `adb shell sh /tmp/woa-msc.sh status`. It must list `/dev/block/sda` as shared disk.
- Try another USB port or cable; run `woa-msc.sh off` and `on` again.
- The log is in `/tmp/woa-msc.log` on the phone (`adb shell cat /tmp/woa-msc.log`).

**adb does not come back after `woa-msc.sh`**
- Force-restart the phone (hold Power + Volume down).

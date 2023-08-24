# List of parameters

## Platform device entries

### Webcam

| | |
|-|-|
Location | `/sys/devices/platform/msi-ec/webcam`
Access | Read, Write
Valid values | on, off
Possible EC addresses | 0x2e

This entry enables/disables the integrated webcam (same way the keyboard button does it)

### Webcam Block

| | |
|-|-|
Location | `/sys/devices/platform/msi-ec/webcam_block`
Access | Read, Write
Valid values | on, off
Possible EC addresses | 0x2f

This parameter disables the integrated webcam and blocks it from being enabled by a keyboard button. `on` means the webcam is blocked


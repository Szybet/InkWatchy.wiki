# How to reset the device?
You can't reset the Watchy v2 with a button combination. You need to either:
- Power cycle the device: disconnect usb and the battery then plug it back in
- Use esptool from your PC, for example like that: `esptool chip_id`. You need to install it, look here: https://github.com/espressif/esptool/releases
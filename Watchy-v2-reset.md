# How to reset the device?
You can't reset the Watchy v2 with a button combination. You need to either:
- Power cycle the device: disconnect usb and the battery then plug it back in
- Use esptool from your PC, for example like that: `esptool chip_id`. You need to install it, look here: https://github.com/espressif/esptool/releases
- Use a web tool described [here](https://github.com/Szybet/InkWatchy/wiki/Trying-out-the-demo-firmware) and click the reset button
![image](https://github.com/user-attachments/assets/c9375fb5-21b8-4294-93af-08b73f2b7e70)


Keep in mind
- Use a usb cable with data lines
- Use a USB 2.0 connection (3.0 won't work)
- You might need to install a driver if you are on windows, because it's 2024 and windows needs drivers for the chip CP2102 from 20 years ago. Use linux lol 
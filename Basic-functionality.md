### Operating the watchface
Look at the video, you will figure out the rest. You can configure watchface modules (the thing at the bottom) in `config.h` obviously

[Kooha-2024-04-29-22-38-18.webm](https://github.com/Szybet/InkWatchy/assets/53944559/ef565b8c-5368-4eef-bdff-98cb2a7d4ace)

### Time setup
Go to `src/defines/config.h` and look for `TIME_OFFSET_S` and set it to your value. It's just offset from UTC0 time in seconds. 

After that, flash your device. To sync the time with the internet (NTP) look at the next step

### Wifi setup & Turning on wifi
Go to `src/defines/confidential.h` and in `WIFI_SSIDX` and `WIFI_PASSX` put your wifi name and password. You can use many wifi network, up to 10 

After that, input other confidential values as open weather key, coin lib key etc. After that, flash your device

to trigger syncing, dependent on your configuration in `config.h` connect your watchy to USB power. It will automatically sync after it detects it's charging, it can take a few seconds. Otherwise, trigger the sync manually like that:

[Kooha-2024-04-29-22-26-22.webm](https://github.com/Szybet/InkWatchy/assets/53944559/587a32ee-4f8d-49fa-a352-f2329c4aa6be)
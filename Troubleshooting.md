### General troubleshooting / catching bugs / helping me improve the firmware guide
- If your firmware crashed, try retrieving the coredump. I have a tool for that in `resources/tools/other/tasks/taskerEsp.sh` but it's not easy to use
- If you want to catch odd behavior, try to replicate it with logs enabled. Enable DEBUG option and PUT_LOGS_TO_SERIAL, PUT_LOGS_TO_FS to your will. you can retrieve logs from littlefs using the resource task.
- With DEBUG on, DEBUG_SLOWER on and only PUT_LOGS_TO_FS on you can achieve good performance while still getting logs for later, if the issue is hard to catch

### Your newly uploaded firmware looks like this?
![image](https://github.com/Szybet/InkWatchy/assets/53944559/c2424301-219d-41b3-9bef-9d2cc47a2fd4)
- Somehow imagemagick is too old. That's weird, I use a dynamically downloaded one, newest one. Contact me.

### Or like this?
![image](https://github.com/Szybet/InkWatchy/assets/53944559/a0d4a893-ba7a-4610-855c-8cce9a6ffcf5)
- Your littlefs filesystem is corrupted / not uploaded / failed to mount. What have you done?... You can grab one from actions / releases "used" source code and upload it to check where is the problem.

### Wifi not working?
Maybe your NVS is corrupted?: `esptool.py erase_flash` and re-upload your firmware

### Other weird issue? `ESP_RST_INT_WDT`?
`esptool.py erase_flash` and re-upload your firmware. Maybe will help.
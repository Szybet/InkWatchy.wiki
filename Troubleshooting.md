### Windows.
- If you try compiling on windows and you uncounter problems like "file not found" execute this in the terminal inside of the container: `find . -type f -exec dos2unix {} \;` (maybe you will need to install this command via `sudo apt-get install dos2unix`)
- Similar, if you encounter the problem "permissions not found" or smth like that, try this: `find . -type f -name "*.sh" -exec chmod +x {} \;`

### Debugging docker
- Have you installed docker desktop at some point? If `docker context ls` shows 2 entries, something is wrong, executing `docker context use default` may fix it.
- Credentials / login problem fix: https://stackoverflow.com/questions/65896681/exec-docker-credential-desktop-exe-executable-file-not-found-in-path
- For errors related to network, virtual interfaces, because you probably messed up your network setup, look here: https://stackoverflow.com/a/40524603/22437723

### Debugging resources generation, platformio
- Set your dns to 1.1.1.1

### General troubleshooting / catching bugs / helping me improve the firmware guide
- Did it crashed / panicked? [Get the coredump](https://github.com/Szybet/InkWatchy/wiki/Retrieve-a-coredump)
- If you moved from one firmware to mine, consider erasing the flash fully first
- If your firmware crashed, try retrieving the coredump. I have a tool for that in `resources/tools/other/tasks/taskerEsp.sh`
- If you want to catch odd behavior, try to replicate it with logs enabled. Enable DEBUG option and PUT_LOGS_TO_SERIAL, PUT_LOGS_TO_FS to your will. you can retrieve logs from littlefs using the resource task.
- With DEBUG on, Some options optimised for speed and only PUT_LOGS_TO_FS on you can achieve good performance while still getting logs for later, if the issue is hard to catch

### Your newly uploaded firmware looks like this?
![image](https://github.com/Szybet/InkWatchy/assets/53944559/c2424301-219d-41b3-9bef-9d2cc47a2fd4)
- Somehow imagemagick is too old. That's weird, Contact me.

### Or like this?
![image](https://github.com/Szybet/InkWatchy/assets/53944559/a0d4a893-ba7a-4610-855c-8cce9a6ffcf5)
- Your littlefs filesystem is corrupted / not uploaded / failed to mount. What have you done?... Follow the wiki again, you probably skipped one step, or look at the logs when generating resources.

### Maybe like this?
![image](https://github.com/user-attachments/assets/8547da9d-9cb2-468a-b121-6d88c8eabd7a)

(Grey color, kind of)

You are very unlucky, ~~well anyway uncomment `-D SCREEN_PARTIAL_GREY_WORKAROUND=1` in `platformio.ini`.~~ It's turned on at default now, try to disable it then? **This is an experimental fix, while I tested it many times, still, as this whole firmware, do it for your own risk**

If it still happens try to SCREEN_FULL_WHITE_WORKAROUND=1 in the same way as above
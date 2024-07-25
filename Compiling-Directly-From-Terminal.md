# InkWatchy Compilation through Terminal  
  
  **This is by no means a definitive instruction set. This is built with Arch users in mind that has an extreme and unhealthy disdain for modern IDEs (Looking at YOU, Arduino IDE with Electrun and BS Code), think IDEs are bloat (Looking at YOU again Arduion IDE with Electrun and every other Electron-built thing in existence... Thanks, Google) and would rather reject modernity and return to Terminal.**
  
  *If you previously had Docker-Desktop installed, PLEASE prune all the config files of both it and Docker completely.  It WILL screw things up if you don't.  Also, make sure Docker-Desktop is NOT your defaulted use of Docker, as it WILL change itself to default if installed, and keep it there even after uninstalling.*
  
  ***NOTE: Podman works as a drop-in replacement for Docker, make sure you have both*** `podman podman-docker` ***installed before attempting to compile.  Tested and confirmed working as of July 2024***
  ___
  ## Known Prerequisites
  
 > `git, docker, docker-buildx`
  
  Make sure docker service is started before beginning. Please have these preinstalled before continuing on.  There will be specific differences in compiling for Watchy v3s that will be listed later.
  
  **NOTE**: Another possible necessary prerequisite, depending on your user profile permissions or if you're using Podman instead of Docker, is also having `99-platformio-udev.rules` installed.  More details are at https://docs.platformio.org/en/latest/core/installation/udev-rules.html
  
  ___
  ## Git Cloning InkWatchy Repository
  
 > `~ git clone https://github.com/Szybet/InkWatchy.git`
  
  The root of the repository will be referred to from here on out as '[$InkWatchy]' from here on out.  Please make sure you don't type in the brackets ("[]") along with your command, unless directly instructed to do so.
  
  ___
  ## Setting up Docker
  From terminal, enter
  
>  `~ docker buildx build /[$InkWatchy]/resources/tools/other/compile/  --tag [ImageTag/ImageID]`
  
Tagging isn't completely necessary but will make things a lot easier to find.  The Tag name will be referred to as `[ImageTag/ImageID]` henceforth.
  
This is where the Dockerfile should be, it should immediately start building the Docker instance here. 
  
Type in  `~ docker images` to confirm.

Next (And the reason I don't mess with Docker too often), insert this bit of code in.  Make sure everything here gets copied properly, as this is very important to not completely screw up.  
  
  **Make sure you're in the root of the InkWatchy repository**, either through cd or opening another terminal there.
```
~ docker run --privileged \                                                                                                        
  --mount type=bind,source=/dev/,target=/dev/,consistency=consistent \
  --mount type=bind,source=$(pwd)/.platformio/,target=/root/.platformio/,consistency=consistent \                                                                                                      
  --mount type=bind,source=$(pwd)/.esp-idf/esp-idf/,target=/root/esp-idf/,consistency=consistent \                                                                                                             
  --mount type=bind,source=$(pwd)/.esp-idf/espressif/,target=/root/.espressif/,consistency=consistent \
  --mount type=bind,source=$(pwd)/,target=/workspaces/InkWatchy/,consistency=consistent \
  -it [ImageTag/ImageID] /bin/sh
  
  ```
 
 You'll be implanted into the shell of the current docker instance.  If you see a `#`, you're in the right place.
 
 ___
 ## Precompiling Setup Within Docker Instance
 
Now that you're a proper ghost in the shell,  we need to get Platformio installed there. Run these two commands, one after another.

```
curl -fsSL -o /tmp/get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
python3 /tmp/get-platformio.py
```

If done properly (with all the previous builds properly made), then you should be able to run `pio` from the root of the Docker instance, with no problem.

Change your current directory with this command:

> `cd /workspaces/InkWatchy`

This is where the fun of compiling the actual firmware begins...  
  
  **NOTE: Watchy V3 owners may have to do this step,** `echo Watchy_3 > /tmp/inkwatchy_env` , **to get a properly compiled firmware for your device.  A fix may be implemented for this soon**
  
  ____
  ## Compiling and Setup of InkWatchy Firmware
  
  Making sure you're in the right directory with `cd /workspaces/Inkwatchy`, type in this command...  
    
   Watchy V2 users:
    
>   `./resources/tools/other/tasks/taskerCompile.sh`
    
  Watchy V3 users:
  
> `PLATFORMIO_ENV_NAME=Watchy_3 ./resources/tools/other/tasks/taskerCompile.sh`
  
  You should find yourself at this screen below.
  
 
  
  ![](../../../tmp/Spectacle.mICcPW/Screenshot_20240718_213513.png)
  
 Select `2 First build` and `OK` to continue.

**NOTE: When firmware has finished compiling, you can (and should) change some of the settings in** `[$InkWatchy]/src/defines/config.h` **and** `[$InkWatchy]/src/defines/confidential.h` **to suit your needs with Wifi, timezones, sleep timeout, etc.**

If recompiling is needed (after adjusting settings mentioned above), do this at 

>`pio run -e Watchy_2` (For Watchy v2 owners)

>`pio run -e Watchy_3` (for Watchy v3 owners)

___
## Sending Firmware to Your Watchy Device

First, after plugging the device in with a USB data cord (Recommended to plug into a USB 2.0 or older slot; also check with other cables as many of them are charge-only cables with no data lines) hold the top two buttons (Back and Up) on your device for 5-6 seconds, then let go the Back button (the one on the left) before letting go the Up button.  Depending on your desktop environment, you should be able to hear a Device Connected sound or receive a message.  This puts the device in bootloader mode, getting it ready to accept the new firmware.

Inside the Docker shell instance, run
>`pio run -t upload -e Watchy_2` (for Watchy v2 owners)

>`pio run -t uploud -e Watchy_3` (for Watchy v3 owners)


Even though there should be failsafes to keep the device from turning into an absolute brick, there's some good practices you should adhere to.  Such as this one -- ***DO NOT REMOVE YOUR DEVICE FROM USB OR MESS WITH IT WHILE FLASHING FIRMWARE!***

After your device has received the firmware, reset it by holding both top two buttons again (Back and Up) for 5 seconds, this time releasing the Up button (the one on the right) before releasing the Back button.  Your device should show a new screen from your InkWatchy firmware you just flashed.  Enjoy, and you're welcome.
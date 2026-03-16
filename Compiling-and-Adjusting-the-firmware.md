## Just before you start...
- In [Q&A](https://github.com/Szybet/InkWatchy/wiki/Q&A) I explained why this process is so complicated. If you want you can just use the demo binary.
- As noted in the readme, if all of this is too much for you I can manage your personal firmware for a small coffe
- the Q&A contains some answers to some questions, and the troubleshooting guide contains solving common problems, look it up too

## Note for windows users:
- [Stop using windows, microsoft will spy on you even more because of the AI thing. Go linux. Love the penguin.](https://news.itsfoss.com/microsoft-windows-creepy-ai-move/)
- There are 2 paths you can take:
   - Follow this [Tutorial](https://github.com/Szybet/InkWatchy/wiki/Compiling-on-Windows) for Compiling on Windows using WSL, it's the best way you can go with, probably
   - Use this tutorial here, which may be easier but at the end you will need to write 2 windows scripts to flash the firmware. I'm still looking for a windows guy who is able to do that...

### If you don't want to use wsl:
- You can compile it in the devcontainer but you can't flash it, you could figure out an external script with esptool to flash everything what's needed, but this work needs to be done and I don't have windows
- If it's slow: https://forums.docker.com/t/configure-the-number-of-cpus-and-memory-used-by-docker-desktop-on-windows/138329/9

## Note for Mac OS users:
- https://github.com/Szybet/InkWatchy/issues/51#issuecomment-3135450347

## Pre-note about errors
- **Don't worry about errors, warnings until they stop you from doing something.** VScode and platformio is just pity and checks too fast for things and gets confused
- Don't worry about platformio not being able to configure or something, platformio is stupid

# Compiling
1. Make sure you have [docker](https://docs.docker.com/engine/install/) installed and running on your system
   - **Do not use docker desktop, ever.** Use the regular docker engine via the terminal
   - And docker buildx
2. Install **Microsoft** visual studio code, and in it the [devcontainer](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension. (Not flatpack, not snap, direct system package)
3. Get the repo, you can follow this tutorial here: https://www.youtube.com/watch?v=ILJ4dfOL7zs (You can't just download the zip file, you need the whole github repo)
4. Open the repo (Directly this folder, not a parent folder. You should directly see the folders that are seen [here](https://github.com/Szybet/InkWatchy) not a single folder and then those files / folders in it.) in vscode and re-open in in devcontainer, you can do that as you will be prompted or go to view -> command pallete -> and type reopen in devcontainer. Then select the "default" devcontainer configuration. This step will install all needed dependencies.
- Make sure you are actually in the devcontainer, you should see this:

![image](https://github.com/user-attachments/assets/5f1dbfad-15d3-4e15-9824-05489205ca86)

- If nothing appears on the taskbar bellow (There should be colorful buttons from me and some icons from platformio), make sure vscode extensions are installed, the list is [here](https://github.com/Szybet/InkWatchy/blob/master/.devcontainer/default/devcontainer.json#L5). It can take a while to install them, or you need to trigger it yourself. A little tutorial on that [here](https://code.visualstudio.com/docs/editor/extension-marketplace)
- Don't do anything until the platformio notification on the right bottom side disappears.
5. Select your platformio environment for your device, like that (It's on the bottom panel, will appear when platformio extension is installed):

![image](https://github.com/Szybet/InkWatchy/assets/53944559/1bdb9dae-6f0d-4f51-bb21-b1676033bb37)

6. Click the purple "Compile" button (not the one from platformio) that appeared on the taskbar on the bottom. 

![image](https://github.com/user-attachments/assets/0e5e82ed-e123-439e-b7d2-a6dea1718e07)

Then the "First build" button. It will setup everything and built it, after that you can use the provided platformio buttons / functions.

7. Now you can use platformio buttons

![image](https://github.com/Szybet/InkWatchy/assets/53944559/e63fcdd1-19a2-455e-b69f-192e8b8661f1)

Hover over those buttons to get a hint about what they do. You should be mostly interested in:
- Build, to build the firmware if there are any changes to `.h` files
- Upload, to upload the updated firmware to the device (firmware, not the resources/filesystem, for that is another button elsewhere)

8. Now your watchy screen should change, but it's ugly. To upload resources, click this button:

![image](https://github.com/user-attachments/assets/37c8a386-81d5-416f-9e3e-dda552d463cb)

Then "Flash filesystem" button

## $${\color{red}Attention: \space To \space customise \space the \space firmware, \space enable \space features,}$$  
## $${\color{red}follow \space this}$$ [wiki page](https://github.com/Szybet/InkWatchy/wiki/Basic-functionality) $${\color{red}also \space for \space sure \space read \space this}$$ [*important part*](https://github.com/Szybet/InkWatchy/wiki/Basic-functionality#enabling-other-features)

Now continue to other wiki pages (on the bar on the right) for further guidance or contact me directly for questions
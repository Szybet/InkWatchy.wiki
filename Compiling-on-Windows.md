Guide made by jbr929

## Notes
- If you get an error "Command not found" or something like that, you might need to execute all the commands found here, after "RUN" (Without the run): https://github.com/Szybet/InkWatchy/blob/master/resources/tools/other/compile/Dockerfile
- If you still get those errors:
    - You might want to follow the "compile directly in linux terminal" guide but in your wsl terminal, skipping the docker initialisation steps.
    - If you still (so in the terminal) get errors about command not found (Like pio, cargo, rustup etc.) try this command, then try again: `export PATH="$PATH:$HOME/.platformio/penv/bin:$HOME/.cargo/bin"`

## Prerequisites
Make sure you have WSL2 installed and running \
https://learn.microsoft.com/en-us/windows/wsl/install \
Latest usbipd-win \
https://github.com/dorssel/usbipd-win/releases  

VS Code extensions: \
Remote Development with the extention pack \
https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack

## Install Python interpreter for PlatformIO
Open terminal and execute:
(powershell)
```
wsl -u root
apt install python3-venv -y
```
## Passthrough Usb Connection
https://learn.microsoft.com/en-us/windows/wsl/connect-usb 
1. **Close and reopen powershell as administrator**
2. Execute (powershell)
```
usbipd list
```
3. Try to identify your watchy BUSID. For example mine was 2-2 (remember to change it) and execute:

![image](https://github.com/user-attachments/assets/7c733676-5b92-46a5-a7f1-0fa4e9a7f5a7)
```
usbipd bind --busid 2-2
usbipd attach --wsl --busid 2-2 
```
**If you get** `usbipd: error: There is no WSL2 2 distribution"](usbipd: error: There is no WSL2 2 distribution running;` **or similar, open ubuntu and try again**

![image](https://github.com/user-attachments/assets/827afa31-3e24-4fb7-886c-87ab88544698)

### How to check if its working
Execute (powershell)
```
wsl -u root
lsusb
```

## Connect to WSL
1. From VS Code select Remote host (blue icon, bottom left) -> Connect to WSL `OR` view -> command pallete -> and type Connect to WSL \

![image](https://github.com/user-attachments/assets/796783cd-0bea-4fb0-af1b-8c1ab7dcd625)

![image](https://github.com/user-attachments/assets/4e0dc3e3-6516-4437-a12a-20e930c88581)

2. You should now see `WSL: Ubuntu` \
![image](https://github.com/user-attachments/assets/aaa8f2d5-3cbc-4da9-8169-0302b9ac2be0) 

## Clone and compile 
1. Clone the Repository, you can follow this tutorial here: https://www.youtube.com/watch?v=ILJ4dfOL7zs \
![image](https://github.com/user-attachments/assets/f90634d6-36c6-4142-a95a-2948bd9ce139) \
![image](https://github.com/user-attachments/assets/c6325355-ef4a-44a2-bbc7-07135e9d2e26) \
![image](https://github.com/user-attachments/assets/c710eefb-08b8-47b6-8e52-e6ed55f4a26e) \
Press ok
2. Open the repo \
![image](https://github.com/user-attachments/assets/d7f3e0db-4111-431a-8149-4050d63a3814)

3. Reopen in Container (bottom right) \
![image](https://github.com/user-attachments/assets/fafee34c-6765-490b-aca5-91e57741bea3)

4. Choose `default` (middle up) \
![image](https://github.com/user-attachments/assets/76ac3e7f-a5e1-452e-927a-5a6412de8ebe)

5. Make sure the required extensions are installed/installing \
![image](https://github.com/user-attachments/assets/46a34afa-d523-4b71-ad7d-6497f14afa97)

6. Wait for everything to install and press `Reload Now` (bottom right) \
![image](https://github.com/user-attachments/assets/ecfa9248-36fd-4b9f-afdf-2688e1025e16)

7. Press `Compile` (bottom left) and select `2 First build` \
![image](https://github.com/user-attachments/assets/9f22d27c-e0dc-4ea1-bc8f-de861d7523fe) \
![image](https://github.com/user-attachments/assets/f1308b45-3432-4a9a-9b0e-28f742775d36)

8. After everything is finished (don`t worry, it might take some time), you can now use PlatformIO interface and buttons

9. Upload \
![image](https://github.com/user-attachments/assets/724d3bc8-f916-4d71-b577-8a6c246cfee4) \
If your device is not found go back to Passthrough Usb Connection

10. Press Resources / Filesystem (bottom left) and select `1 Generate Resources`. After its done go back and select `2 Flash Filesystem` \
![image](https://github.com/user-attachments/assets/0b00a5f8-d585-47f5-90fa-9d3f3e207427) \
![image](https://github.com/user-attachments/assets/4bf45bd8-4f09-4cfd-beb6-da900db4b8f2)

11. Thats it, enjoy your inkwatchy

## $${\color{red}Attention: \space To \space customise \space the \space firmware, \space enable \space features,}$$  
## $${\color{red}follow \space this}$$ [wiki page](https://github.com/Szybet/InkWatchy/wiki/Basic-functionality) $${\color{red}also \space for \space sure \space read \space this}$$ [*important part*](https://github.com/Szybet/InkWatchy/wiki/Basic-functionality#enabling-other-features)

Now continue to other wiki pages (on the bar on the right) for further guidance or contact me directly for questions
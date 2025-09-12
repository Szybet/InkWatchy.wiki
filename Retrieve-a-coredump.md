Coredump is the optional info saved on an esp32 of the latest crash. Luckly InkWatchy enables it and automates the process of retrieving it. Step by step:

Notes:
- You don't need a debug build for this to work
- # Don't recompile / change config.h then recompile - You need the same build on your PC as on your device

### First setup:
1. Click this button (Or if you are in terminal only: `PLATFORMIO_ENV_NAME=$ENVNAME ./resources/tools/other/tasks/taskerDebug.sh`):

![image](https://github.com/user-attachments/assets/02d2621b-acec-4eb2-aa4a-7f071566b614)

Then this button:

![image](https://github.com/user-attachments/assets/a86fa56a-cdad-43ed-9fee-3df9c7fa5365)

From now on the process will be called "Launch coredump"

It will now download some things, it can take time, then it will fail

2. ~~Go to `resources/tools/other/debug/getCoreDump.sh` and follow the instructions on top of the file~~ **Not needed anymore**

### Retrieving it:
1. Connect your watchy to your PC, make sure it's connected, it's seen
2. Make sure platformio monitor is not launched
3. Launch coredump
4. Copy the text for me to analyse

Done
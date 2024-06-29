## Just before you start...
- In [Q&A](https://github.com/Szybet/InkWatchy/wiki/Q&A) I explained why this process is so complicated. If you want you can just use the demo binary.
- As noted in the readme, if all of this is too much for you I can manage your personal firmware for a small coffe

## Note for windows users:
- [Stop using windows, microsoft will spy on you even more because of the AI thing. Go linux. Love the penguin.](https://news.itsfoss.com/microsoft-windows-creepy-ai-move/)
- Skip all the "resources" thing, It's not supported on windows. Instead grab a release firmware "demo" flash it, then get the "used" source and copy it's resources folder into your folder. Then go to `src/defines/templates` and copy all files like that: `gifnoc-template.h` to `src/defines/` as `config.h`. Then you can just use platformio to upload your firmware but the things you can adjust are limited. This should in theory work, but not tested. If you want to work on it, please contact me

# Compiling
1. Make sure you have [docker](https://docs.docker.com/engine/install/) installed and running on your system
2. Install Microsoft visual studio code, and in it the [devcontainer](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension.
3. Open the repo in vscode and reoplen in as a devcontainer, you can do that as you will be prompted or go to view -> command pallete -> and type reopen as devcontainer. This step will install all needed dependencies.
4. Click the "Compile" button that appeared on the taskbar on the bottom. Then the "First build" button. It will setup everything and built it, after that you can use the provided platformio buttons / functions.
   - Don't worry about errors, warnings. There is a pre step that uses ninja to prepare esp idf things, it will fail by design but it will provide further files for the build. The compile command runs 2 times for that reason. TLDR: don't worry until it stops and there is an error at the end. If you are a wizard and want to help me fix this behavior, you know what to do.

Now continue to other wiki pages for further guidance or contact me directly for questions

If you don't want to use vscode / docker you are basically on your own, you can ask me for directions, or make pull request for supporting this way of life... Some notes for you:
- Because of platformio being stupid, purge your `~/.platformio` folder before opening the repo
- Look at the dockerfile at what you need to install
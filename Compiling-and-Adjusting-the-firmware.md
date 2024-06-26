## Just before you start...
- In [Q&A](https://github.com/Szybet/InkWatchy/wiki/Q&A) I explained why this process is so complicated. If you want you can just use the demo binary.
- As noted in the readme, if all of this is too much for you I can manage your personal firmware for some small donation

## Note for windows users:
- [Stop using windows, microsoft will spy on you even more because of the AI thing. Go linux. Love the penguin.](https://news.itsfoss.com/microsoft-windows-creepy-ai-move/)
- Skip all the "resources" thing, It's not supported on windows. Instead grab a release firmware "demo" flash it, then get the "used" source and copy it's resources folder into your folder. Then go to `src/defines/templates` and copy all files like that: `gifnoc-template.h` to `src/defines/` as `config.h`. Then you can just use platformio to upload your firmware but the things you can adjust are limited.

# Compiling
1. Install dependencies. For now only for debian based systems you will be prompted to install them automatically. You need to make sure you have those thing:
- `wget` command
- `mutool` command. Can be usually found as "mupdf-tools"
- `xxd` command
- `python3-unidecode` - python unidecode module
- `libfreetype-dev`, `libfreetype6`, `libfreetype6-dev`- freetype library
- `python3-venv` - python virtual environment
- `libltdl` - Libtool
- `make` - command
- `build-essential` - `g++` and `gcc` commands
- `automake` - GNU Automake
- `pio` command - platformio installed in the system globally.
- `dialog` command
- `ninja` build system, probably `ninja-build`

`imagemagick`, `esptool`, `mklittlefs` will be installed on the first run

2. Run this command: `./resources/tools/other/easySetup.sh`. It's a smaller version of `demoMaker.sh`. It will setup everything what's needed. It will select the `min` environment. If you use vscode not the cli for platformio, or want to tinker with the env (you shouldn't probably):
    - Read `platformio.ini` (Do **not** edit it) and choose your env. Don't use the default one for reasons. You propably want to select the `min` one. Remember to do that too if you use platformio on the terminal. Select the platformio env before running `generate.sh`. If you are not using vscode, you will need to set `PLATFORMIO_ENV_NAME` as I can't detect it without vscode. You will be prompted for that anyway. If you choose a different env than `min` then you will need to replicate the steps run in `easySetup.sh` but for your own configuration.

        In vscode the selector is on the bottom toolbar

        ![image](https://github.com/Szybet/InkWatchy/assets/53944559/4e355735-b527-441a-8bef-5b03853a241e)

3. The previous step will create your personal config files. You can now adjust values in `config.h` and `confidential.h` (in `src/defines/` directory) to your needs. **DO NOT EDIT ANYTHING IN TEMPLATES DIRECTORY**
   - DEBUG and various other debugging options are helpfull to debug things but eat battery. On the final compilation disable them
   - To enable all bitcoin data, you need a coinlib api key. If you can't create an account there because of no verification email, just create an account directly with google. I have already emailed them about the issue. If no api key is supplied, It will only show the block clock.
   - That's the place to enable book, vault features and all others.
4. You can now upload your firmware. If something doesn't work, read the Notes in the [demo firmware wiki](https://github.com/Szybet/InkWatchy/wiki/Trying-out-the-demo-firmware)
5. You will need to reupload your littlefs because the partition table is generated dynamically to adjust memory usage. To do that there are "tasks"
- In vscode install this extenstion: `actboy168.tasks` and the resources button is what interests you the most.
- In cli you can launch the tasks directly like that: `resources/tools/other/tasks/taskerResources.sh`

## Overall notes
- Depending on your changed configuration, if platformio complains that the app is too big go to `resources/tools/fs/templates` and copy `snoititrap-template.csv` as `resources/tools/fs/in/partitions.csv`. Now it should compile. After that run `generatePartTable.py` just like `easySetup.sh` does it

Now continue to other wiki pages for further guidance or contact me directly for questions

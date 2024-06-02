Note for windows users:
- [Stop using windows, microsoft will spy on you even more because of the AI thing. Go linux. Love the penguin.](https://news.itsfoss.com/microsoft-windows-creepy-ai-move/)
- Skip all the "resources" thing, It's not supported on windows. Instead grab a release firmware "demo" flash it, then get the "used" source and copy it's resources folder into your folder. Then go to `src/defines/templates` and copy all files like that: `gifnoc-template.h` to `src/defines/` as `config.h`. Then you can just use platformio to upload your firmware but the things you can adjust are limited.


# Compiling
1. Read `platformio.ini` and choose your env. Don't use the default one for reasons. You propably want to select the `min` one. Remember to do that too if you use platformio on the terminal. Select the platformio env before running `generate.sh`. If you are not using vscode, you will need to set `PLATFORMIO_ENV_NAME` as I can't detect it without vscode. You will be prompted for that anyway
2. You need to run the `generate.sh` in the `resources` folder. As mentioned before it will convert images and fonts on the fly to header files
   - Run it from the same directory it is placed in via, for example `cd resources && ./generate.sh`
   - Look at the output if you need to install any packages - for debian you will be asked a few times for sudo, it should work automatically. Feel free too contribute for other distros
      - Don't assumie pio will download them. no.
   - Version 6.9.11-60 of ImageMagick (`convert` command) doesn't work, gives black squares as a result. Version 7.1.1-27 works for me. On debian as mentioned the script will try to overwrite it using an appimage
   - You need also `xxd`, newer is better
   - For more dependiecies look at `resources/other/packages.sh`
3. After running `generate.sh`, it will create your personal config files. After that you can adjust values in `config.h` and `confidential.h` (in `src/defines/` directory) to your needs. **DO NOT EDIT ANYTHING IN TEMPLATES DIRECTORY. IT WILL DO NOTHING :(** 
   - DEBUG and various other debugging options are helpfull to debug things but eat battery. On the final compilation disable them
   - To enable all bitcoin data, you need a coinlib api key. If you can't create an account there because of no verification email, just create an account directly with google. I have already emailed them about the issue. If no api key is supplied, It will only show the block clock.
4. For further details and for usage instructions, go to the [wiki](https://github.com/Szybet/InkWatchy/wiki)

To update the firmware to a newer commit:
- pull the repo obviously
- If you are updating to a new release, run the First build button (as in the setup). If something doesn't work and you are not updating to a new release, try the first build button anyway, as a first step for troubleshooting
- Update your `config.h` and `confidential.h`:
   - Use a diff tool (or the one included with [vscode](https://vscode.one/diff-vscode/)) and update the files with the new values. The files you are looking to compare against are the template files, located at `src/defines/templates`. The names are reversed, so compare them accordingly.
   - Or if you don't care about your changes or didn't changed anything, just delete the files. The next step will regenerate them. Deleting one of them will update both of them. Update the scripts if you don't want this to work like that
- Click the purple compile button, then "Update build" button to compile

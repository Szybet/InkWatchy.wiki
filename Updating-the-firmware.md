To update the firmware to a newer commit:
- pull the repo obviously
- Update your `config.h` and `confidential.h`:
   - Use a diff tool and update the files with the new values
   - Or if you don't care about your changes or didn't changed anything, just delete the files. The next step will regenerate them. Deleting one of them will update both of them. Update the scripts if you don't want this to work like that
- Click the purple compile button, then "Update build" button to compile

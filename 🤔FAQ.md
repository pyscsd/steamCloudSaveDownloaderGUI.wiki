### Windows SmartScreen is blocking the app
1. Please right click the file and select properties.
2. Check the `Unblock` box near the bottom of the dialog.
3. Press `OK`
4. Re-run the scsd-gui

### Status Bar Shows Already Downloading but No Saves Are Downloaded
If scsd-gui crashed, the lock file might be left on the file system.
1. Close scsd-gui first
2. Goto `%userprofile%\scsd` in Windows Explorer
3. Check if `.scsd.lock` exist, delete it if so.
4. Restart scsd-gui
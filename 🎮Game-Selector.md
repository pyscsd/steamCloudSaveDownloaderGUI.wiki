This is the main window you will see when you open scsd-gui

## Menus
<p>
<img src="https://github.com/user-attachments/assets/574f305a-b620-45a7-9ede-f3a77f846f6b" width="70%">
</p>

- Session
  - Login
    - Self explanatory.
  - Logout
    - Logout from Steam Cloud. Download features will be disabled.
- Options
    - Opens [Option Dialog](https://github.com/pyscsd/steamCloudSaveDownloaderGUI/wiki/%E2%9A%99%EF%B8%8FOptions)
- Refresh
    - Get the game info from Steam Cloud without downloading
- Download
  - Download outdated games right now. Outdated games are defined as "Last Updated" older than "Last Played"
  - Hold `Shift` and press this button to check all games on Steam Cloud regardless outdated or not
- About
  - Info about this program.
- Quit
  - Quit scsd-gui directly.
- Stop
  - Only shown if download is in progress.
  - Press to stop download.
- Auto Download (30)
  - Shows how many minutes left before the next auto download.
  - The 30 means next auto download is in 30 minutes.


## Game Selector & Filter
<p>
<img src="https://github.com/user-attachments/assets/2503ccef-59f9-4943-a018-65083086c532" width="70%">
</p>

- Double click game
  - Opens [Saves Info Dialog](https://github.com/pyscsd/steamCloudSaveDownloaderGUI/wiki/%F0%9F%92%BESaves-Info-Dialog)
- Filter
  - Entering `App ID` or `game name` at the input box with placeholder "Search APP ID / Name"
- Sort
  - Clicking the headers (e.g. Name, Last Updated) will sort the rows accordingly.

- Columns:
  - **Enable**: Checked to download the game saves. Unchecked to skip download saves for this game.
  - **Header**: Game Preview
  - **App ID**: App ID of the game
  - **Name**: Game name
  - **Last Updated**: Last time scsd-gui has checked Steam Cloud for saves.
  - **Last Played**: Last time you have played this game according to Steam.

## Right Click Menu
<p>
<img src="https://github.com/user-attachments/assets/02474a7c-b964-4d67-8fc4-8769b4461cf2" width="70%">
</p>

- **View Save Files**: Opens [Saves Info Dialog](https://github.com/pyscsd/steamCloudSaveDownloaderGUI/wiki/%F0%9F%92%BESaves-Info-Dialog)
- **Open Saves Directory**: Open the game save directory in file explorer
- **Enable All**: Enable download for all games
- **Disable All**: Disable download for all games

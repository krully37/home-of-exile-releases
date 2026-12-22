# Home of Exile

One window to start a Path of Exile or Path of Exile 2 session: the game, your third-party tools, Path of Building and your websites.

**[Download the latest version](https://github.com/krully37/home-of-exile-releases/releases/latest)**

## Install

1. Download `HomeOfExile-….zip`, right-click it and choose **Extract All**.
2. Open the folder and start **Home of Exile.exe**.
3. Windows may show "Windows protected your PC", because the program is not signed. If you trust where you got it, choose **More info**, then **Run anyway**.

On the first start it looks for the Path of Exile tools you already have, and adds only the ones you tick. It reads names and folders on your PC and sends none of it anywhere. To search again later: **Settings**, then **Find my tools**.

## Add a tool by hand

1. **Find its file.** For an icon on the desktop or in the Start menu, right-click it and choose **Open file location**. For an AHK script, it is the `.ahk` file itself.
2. **Drag it onto the window**, or press **Add** and click the box to browse.
3. **Tick the presets** that should start it, for each game.
4. **Press Add.** You can change everything later with the ⋯ button on its row.

Other things you can add from the same **Add** box:

- **Website:** paste its address.
- **GitHub project:** paste its link. The hub downloads it and offers its updates.
- **Several sites at once:** save your open tabs in a bookmark folder (Ctrl+Shift+D), then choose **Browser tab set**.
- **A command:** put it in a `.bat` file or a shortcut, and drag that.

## Use

- **Presets:** choose League start or Endgame under Play. Tick the tools and sites each one should start.
- **Play** starts what is ticked. **Swap** closes what the other preset does not use. **Stop** closes the tools it started, never the game.
- **Add** a program, AHK script, shortcut, zip, folder, website or GitHub project by dropping it on the window.
- **Ctrl+Alt+H** shows or hides the window. You can change it in Settings.

## Good to know

- Needs Windows 10 or 11, 64-bit. AHK scripts need [AutoHotkey](https://www.autohotkey.com/).
- Play starts the Steam version of the game. With the standalone version, start the game yourself, or untick "Starts game" in Settings.
- It contacts GitHub to look for tool updates, and websites once to get their icon. It sends nothing about you.
- To update: right-click its tray icon, choose **Quit**, and replace the folder. Your setup is kept in `%LOCALAPPDATA%\HomeOfExile`.

Not affiliated with Grinding Gear Games. Third-party licences are in the `licences` folder of the download.

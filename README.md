# Home of Exile

One window to start a Path of Exile or Path of Exile 2 session: the game, your third-party tools, Path of Building, and shortcuts to your websites.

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

- **Website:** paste its address. It becomes a shortcut that opens in your browser.
- **GitHub project:** paste its link. The hub downloads it and offers its updates.
- **Several sites at once:** save your open tabs in a bookmark folder (Ctrl+Shift+D), then choose **Browser tab set**.
- **A command:** put it in a `.bat` file or a shortcut, and drag that.

## Private projects

For a tool on a private GitHub project, you need a GitHub account that was invited to it.

1. Press **Add** and paste the project's link.
2. Press **Copy code and open GitHub**, paste the code there and confirm. Once per PC.
3. If it asks which file, take the recommended one, then press **Add**.

The hub can only read, and never sees your password. The sign-in stays on your PC, encrypted, and is never part of an export. **Settings** has the button to sign out.

**You own the project?** [Give the hub access to it](https://github.com/apps/home-of-exile/installations/new) once: choose **Only select repositories**, pick the project, and press Install. Your friends then get its updates.

## Use

- **Presets:** choose League start or Endgame under Play. Tick the tools each one should start. Websites open when you click them.
- **Play** starts what is ticked. **Swap** closes what the other preset does not use. **Stop** closes the tools it started, never the game.
- **Add** a program, AHK script, shortcut, zip, folder, website or GitHub project by dropping it on the window.
- **Ctrl+Alt+H** shows or hides the window. You can change it in Settings.

## Trade links

The **Trade** tab keeps your searches from the official trade site, by league and category.

1. Search on the trade site and copy the address.
2. Open the hub. It offers to save the link in the folder of its league, with a name, note, tags and colour.
3. Click a link to open it, or open a whole category at once.

Tick what you bought and it folds away. When a new league starts, add it from the league menu and choose which links of the old one to bring along: they then open in the new league.

Trade links stay on your PC: **Export** leaves them out. The hub looks at the clipboard only when you open it, and only keeps a trade link you save.

## News

The **News** button lists official patch notes and balance posts of both games, and tells you when a new one appears. Choose what you hear about in Settings.

## Settings of your tools

Open the ⋯ menu of a tool and choose **Settings**.

- **Copies:** the hub keeps dated copies of a tool's settings, made when something changes and before every update. **Put back** returns to one of them.
- **Values:** change the values of its `.ini` files, which is how most AHK scripts keep their settings.
- If nothing is found, write the place under **Settings file or folder** in the same menu.

## Move to another PC, or share your setup

Under **Settings**, **Export** saves your list, presets, tool settings and own AHK scripts in one file. **Import** reads it on the other PC, or drop the file on the window.

Values that look like passwords, logins or account names are left empty. Scripts go along as they are, so check your own before you share them. Only import files from people you trust: scripts and commands run on your PC.

## Good to know

- Needs Windows 10 or 11, 64-bit. AHK scripts need [AutoHotkey](https://www.autohotkey.com/).
- Play starts the Steam version of the game. With the standalone version, start the game yourself, or untick "Starts game" in Settings.
- It contacts GitHub to look for updates of your tools and of itself, websites once to get their icon, and the official Path of Exile sites for news and league names. It sends nothing about you, except your GitHub sign-in to GitHub if you use private projects.
- To update: when a new version is out, a **New version** button appears next to Add. It downloads, restarts and keeps your setup. If the new version does not start, the previous one comes back.
- Versions before 0.5.0 cannot do that yet: right-click the tray icon, choose **Quit**, and replace the folder once. Your setup is kept in `%LOCALAPPDATA%\HomeOfExile`.

Not affiliated with Grinding Gear Games. Third-party licences are in the `licences` folder of the download.

# Downloads: Anyport, Chemvas, ChemView

**English** | [繁體中文](README.zh-TW.md)

The finished programs, ready to install. Their update buttons get new versions from here.

| Program | What it does | macOS 11 or later | Windows 10 / 11, 64-bit | Linux x86_64 |
|---|---|---|---|---|
| **Anyport** | SSH, Telnet and serial client with a file sidebar | [`.dmg`](Anyport/Anyport_v0.1.5.dmg) | [`.zip`](Anyport/Anyport_v0.1.5.zip) | [`.tar.gz`](Anyport/Anyport_v0.1.5.tar.gz) |
| **Chemvas** | draws chemical structures and reaction schemes | [`.dmg`](Chemvas/Chemvas_v0.4.3.dmg) | [`.zip`](Chemvas/Chemvas_v0.4.3.zip) | [`.tar.gz`](Chemvas/Chemvas_v0.4.3.tar.gz) |
| **ChemView** | builds molecules and shows calculation results | [`.dmg`](ChemView/ChemView_v1.5.7.dmg) | [`.zip`](ChemView/ChemView_v1.5.7.zip) | [`.tar.gz`](ChemView/ChemView_v1.5.7.tar.gz) |

ChemView also runs in a browser: download [`ChemView.html`](ChemView/ChemView.html) and open it.

## Install

- **macOS**: open the `.dmg` and drag the app to Applications. If macOS blocks it the first time, click **Open Anyway** under **System Settings > Privacy & Security**.
- **Windows**: unpack the `.zip` and double-click the `.exe`. If SmartScreen warns, choose **More info**, then **Run anyway**.
- **Linux**: unpack the `.tar.gz` and run the `.AppImage`, or run `./install.sh` for a menu entry.

## Update

Press **Check for updates** in the program:

| Program | Where |
|---|---|
| Anyport | Settings > About and updates |
| Chemvas | Help > About and Updates |
| ChemView | the **?** button at the top right |

## For the maintainer

After `package.sh all`, replace the three packages and `latest.txt` in the program's folder, all in one commit, and change the links above. `latest.txt` holds the version, and the size and SHA-256 of each package; the update button installs nothing that does not match. Keep this repository public and its name unchanged, or the buttons stop working.

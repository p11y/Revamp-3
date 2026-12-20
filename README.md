# Revamp-3
A Skate 3 game created by Claude AI.  
# Skate 3 Launcher V4

JOIN THE DISCORD FOR MORE PROVIDED FILES THAT ARE REQUIRED FOR THE GAME. https://discord.gg/DnHNBxUzb2

An unofficial Windows launcher for **Revamp 3**. It checks your Skate 3 disc image, starts the game in one click, lets you change your skater name, and shows you where every built-in mod lives in the game.

> **No game files are included.** You need your own copy of Skate 3 (a disc image made from your own Xbox 360 disc) and Skate 3 Community Edition. This project isn't affiliated with or endorsed by Electronic Arts.

---

## Features

| Page | What it does |
|---|---|
| **Play** | Starts the game. The PLAY button stays locked until your Skate 3 disc image is verified and the game is found. |
| **Profile** | Shows your skater name and lets you change it. The new name is used in the game and online. |
| **Mods** | Lists the mods built into Skate 3 Community Edition: what each one does, which start off, which need a pack, and where their settings are in the game. |
| **Settings** | Choose your disc image and game, add launch options, and open the game folder. |

- Switch pages at any time, whether or not your disc image is set up yet.
- Checks that your `.iso` really is Skate 3 (Xbox 360 title ID `454108E6`) before it lets you play. It only reads the disc, never changes it.
- No emulator needed.
- Remembers your settings between launches.
- One small `.exe`, nothing to install.

---

## Requirements

- Windows 10 or 11 (64-bit)
- **Skate 3 Community Edition**: `skate.3.exe` with its `gamedata` folder next to it
- **Your own Skate 3 disc image** (`.iso`), made from your own Xbox 360 disc

---

## Installation

1. Download the latest `Skate3LauncherV3.zip` from the **Releases** page.
2. Unzip it anywhere you like.
3. Double-click **`Skate3LauncherV3.exe`**.

> **Windows says "Windows protected your PC"?** The launcher isn't code-signed yet. Click **More info**, then **Run anyway**.

> **Don't rename it to `launcher.exe`.** Skate 3 Community Edition has its own `launcher.exe`, and the same name would replace it if they share a folder.

---

## First-time setup

The launcher looks for the game and the disc image by itself. If both lines on the **Play** page are already green, skip to [Playing](#playing).

Otherwise:

1. Open the **Settings** page.
2. Next to **Skate 3 disc image (.iso)**, press **Browse…** and choose your Skate 3 `.iso`.
3. Next to **Game (skate.3.exe)**, press **Browse…** and choose `skate.3.exe` from your Community Edition folder.
4. Go back to **Play**. Both lines should be green.

**Shortcut:** you can drag either file onto the launcher window instead. An `.exe` is taken as the game, anything else as the disc image.

---

## Playing

1. Open the **Play** page.
2. Check that both lines are green:
   - ✔ *Skate 3 disc image verified*
   - ✔ *Game found*
3. Press **▶ PLAY**.

By default the launcher closes when the game starts. Untick **Close launcher when the game starts** to keep it open.

---

## Changing your skater name

1. **Close the game first.** It only reads your name when it starts.
2. Open the **Profile** page.
3. Type your new name and press **Save** (or Enter).

**Name rules** (the game's own): 1 to 16 characters, using letters, digits, spaces, `-`, `_` or `'`. No space at the start or the end.

**What it changes:** only the `online_name` line in the game's `gamedata\config.ini`. Nothing else in that file is touched. The first time you save, the original file is kept as `config.ini.launcher-backup`.

**Online:** other players see your new name the next time you sign in to EA Nation from the pause menu.

> The **Better Party Play** player names (Player 1 to 4) are separate. Set them in the game under *Game Settings > Mods > Better Party Play*.

---

## Mods

The mods are built into Skate 3 Community Edition. You switch them on and tune them **inside the game**:

**Pause → Game Settings → Mods**

The launcher's **Mods** page shows what each mod does and where its settings are. Scroll with the mouse wheel, the arrow keys or Page Up / Page Down.

### Example: Pop Height (higher jumps)

1. Pause → **Game Settings → Mods → Realistic Mod**
2. Set **Enabled** to **On** (this mod starts off).
3. Go to **Pad Settings → Physics → Pop Height**.
4. Choose 50% to 200%. Higher means your skater pops higher, and 100% is the normal game.

Gravity, Top Speed, Push Strength and the other physics sliders are on the same page. Online play always uses the normal game's settings.

---

## Saves

Your progress is stored in the game's `gamedata\profile` folder:

| File | What it holds |
|---|---|
| `SKATER.P` | Your skater and settings |
| `career-progress.s3host` | Career progress |
| `Skater Setups\` | Saved skater setups |
| `last-position.txt` | Where you last were |

**Start fresh:** close the game, then rename `profile` to something like `profile-old`. The game makes a new, empty profile the next time it starts.

**Go back to an old save:** close the game, rename the current `profile` folder to something else, then rename your old folder back to `profile`.

> Always **rename** save folders instead of deleting them, and only while the game is closed.

---

## Troubleshooting

<details>
<summary><b>PLAY says LOCKED</b></summary>

Open **Settings**. Any red line says what's missing or wrong. Fix it there, or drag the right file onto the window.
</details>

<details>
<summary><b>"Not an Xbox 360 disc image" or "A different game"</b></summary>

Choose the full Skate 3 `.iso`, not a `.zip` or a folder of extracted files. The launcher only unlocks for Skate 3's Xbox title ID, `454108E6`.
</details>

<details>
<summary><b>The game closes by itself</b></summary>

- Make sure the `skate.3.exe` you picked has its `gamedata` folder right next to it. Without it, the game can't find its files.
- Right after the game closes, open `gamedata\last_run.log` in the game's folder. The game rewrites it every time it starts, so check it **before** starting the game again. If it ends with `SHUTDOWN clean`, the game closed normally.
- If `skate.3.exe` disappears from its folder, antivirus or security software may have removed it.
</details>

<details>
<summary><b>My name didn't change</b></summary>

- Close the game before saving a new name, then start the game again.
- Online, sign out and back in to EA Nation from the pause menu.
- Make sure **Settings** points to the right `skate.3.exe`. The launcher changes the `config.ini` in that game's `gamedata` folder.
</details>

<details>
<summary><b>"Windows protected your PC"</b></summary>

The launcher isn't code-signed. Click **More info**, then **Run anyway**.
</details>

---

## Settings file

The launcher keeps your choices in `skate3-launcher.ini`, next to `Skate3LauncherV3.exe`:

```ini
[Launcher]
Iso=<path to your Skate 3 .iso>
Game=<path to skate.3.exe>
Args=
CloseOnRun=1
```

When you update to a new version, put it in the same folder as this file and your settings carry over.

---

## Building from source

The launcher is plain C with the Win32 API. Build it with MinGW-w64:

```sh
x86_64-w64-mingw32-windres launcher.rc -O coff -o launcher.res
x86_64-w64-mingw32-gcc -O2 -municode -mwindows -static \
  launcher.c isocheck.c launcher.res -o Skate3LauncherV3.exe \
  -lcomdlg32 -lshell32 -lgdi32 -luser32
```

| File | What it is |
|---|---|
| `launcher.c` | The window, pages, settings and the Profile name editor |
| `isocheck.c` / `isocheck.h` | Reads the disc image's file table and `default.xex` header to check the title ID |
| `launcher.rc`, `app.manifest`, `icon.ico` | Icon, version info and Windows manifest |
| `build.sh` | The build commands above |

---

## Disclaimer

This is an unofficial fan-made tool. It contains no game code, assets or disc images, and it doesn't modify or decrypt game files. Skate 3 is a trademark of Electronic Arts Inc.
This game is also partly used with Skate 3 Community Edition. 

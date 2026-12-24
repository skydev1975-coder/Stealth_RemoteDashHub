# Stealth Remote Dash Hub
### Your gaming PC's control room, in the palm of your hand.

Turn your phone into a remote for your whole rig. Run one Python file on your PC, open the dashboard on your phone over Wi-Fi, and everything is one tap away:

- 🎨 **RGB lighting:** change colors and brightness on every device, or black it all out
- 🌡️ **Live hardware stats:** CPU, GPU, memory, fans and drive temperatures in real time
- 🎮 **One-tap Steam games:** launch any installed game from the couch
- 🎵 **Music and Spotify:** play your own files or any playlist
- 🌤️ **Weather and clock:** at a glance

No app store and nothing to install on your phone. It works in any browser, on phones, tablets and second monitors. Tip: use your browser's **Add to Home Screen** and it opens like an app.

Ships with one theme, **Stealth Shadow** (monochrome dark), built as the base for more themes ([how to add one](docs/ADDING_A_THEME.md)).

## Demo

<a href="https://antiripple.github.io/apps/stealth-rdh.html"><img src="https://antiripple.github.io/assets/video/Stealth_RDH_demo.jpg" width="240" alt="Watch the 26-second demo"></a>

▶ [Watch the 26-second demo](https://antiripple.github.io/assets/video/Stealth_RDH_demo.mp4)

## Features

| Card | What it does |
|---|---|
| **System Sensor** | CPU, GPU, memory and cooling readings from LibreHardwareMonitor, plus a **Storage** card showing every connected drive's letter, space used (%), temperature and live Read / Write activity (%). Tap the pencil next to a drive to rename it; names are saved on the PC in `drive_names.json`. A **Sensors On/Off** switch turns monitoring off completely to save memory. Drives you plug in later appear on their own. |
| **openRGB Hub** | Pick a target, set a color and brightness, load OpenRGB profiles. Lists every device and zone OpenRGB detects, and lets you **name each header** (Fans, Radiator, ...). |
| **Live Rig Monitor** | Visual rig (exhaust fan, CPU, memory, coolant tank, GPU, radiator) that glows in your current color. |
| **Music Deck Player** | Audio player in the browser: pick files or a folder, playlist queue, seek bar, previous / rewind / play / forward / next. |
| **Music Streamer** | Spotify embed. Paste a Spotify link and press Tune. It is saved in `spotify_playlist.json` and loads on every device at startup. Reset returns to the default playlist. |
| **Steam Games** | Lists every installed Steam game (all library folders) and launches it on the PC. A Lua script does the scanning. |
| **Hub Cast Radar** | Weather and clock, with a **Stream On/Off** switch to stop all weather traffic. |

Also: drag cards to reorder, Span/Hide buttons on every card, DPI and font scaling, and a layout tuned for phones (built around a Samsung Galaxy S23) and portrait windows.

## Arrange your dashboard

Every card can be moved, resized and folded away, so you can set up the dashboard however you like:

- **Move:** drag a card by its **⋮⋮** handle and drop it where you want it.
- **Span:** switches a card between half and full width (on wider screens; phones show one card per row).
- **Hide:** folds a card down to its title bar. Click it again to open the card back up.
- **🔄 Reset Dashboard:** puts every card back to the default layout.

Your layout is saved in your browser, so each phone, tablet or PC keeps its own setup.

## Requirements

- **Python 3.9+**
- **OpenRGB** with its SDK server running (lighting control)
- **LibreHardwareMonitor** with its web server on port 8085 (sensors and drive temperatures). See [docs/LIBREHARDWAREMONITOR.md](docs/LIBREHARDWAREMONITOR.md), including the temperature fix.
- **VLC media player** (optional): plays any audio or video file your browser can't. The Music Deck Player itself plays in your browser.
- A browser on the same network
- Windows is the main target. Sensors, RAM details and drive-letter mapping use LibreHardwareMonitor and PowerShell, which are Windows-only. Lighting, Steam, media and weather do not depend on that.

Python packages are listed in [`requirements.txt`](requirements.txt).

## Quick start (Windows)

```powershell
git clone https://github.com/skydev1975-coder/Stealth_RemoteDashHub.git
cd Stealth_RemoteDashHub

python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

python Stealth_RDH.py
```

Open **http://localhost:5010**. From a phone on the same Wi-Fi, use `http://<your-pc-ip>:5010` (find the IP with `ipconfig`). Linux and Mac steps are in [docs/INSTALL.md](docs/INSTALL.md).

Before the dashboard shows live data:

1. Start **OpenRGB**, open the **SDK Server** tab and click **Start Server**.
2. Start **LibreHardwareMonitor** as Administrator and enable **Options > Remote Web Server > Run**.

## System tray (Windows)

Start `Stealth_RDH.py` and its console window closes by itself. The hub keeps running, and an icon appears near the clock (click the `^` arrow if Windows hides it). It needs two packages, which `requirements.txt` installs (`pip install pystray pillow`). Without them the hub simply runs in the console as before.

Right-click the icon for:

| Item | What it does |
|---|---|
| **Open dashboard** | Opens the dashboard in your browser (also the left-click action) |
| **Copy Hub address** | Copies `http://<your-PC-IP>:5010` so you can paste it on your phone |
| **Open log** | The hub's messages, saved in `Stealth_RDH.log` next to the script |
| **Open app folder** | Opens the folder the hub runs from |
| **Start with Windows** | Tick it to launch the hub, hidden, every time you sign in |
| **Restart** | Restarts the hub (use it after editing settings or `zone_names.json`) |
| **Exit** | Stops the hub and removes the icon |

Starting a second copy just opens the dashboard. To see the console again for troubleshooting, run `python Stealth_RDH.py --console`. `Stealth_RDH.ico` is the same icon as a file, handy for desktop shortcuts.

## Naming your motherboard headers

In the **openRGB Hub** card, each zone has a pencil button. Tap it, type a name such as `Fans`, `Reservoir` or `Radiator`, and press Save. The name shows everywhere that zone appears, including the card's Target label.

Names are stored in `zone_names.json` next to the script, so every device you open the dashboard on shows the same names. You can also edit that file by hand. Full guide: [docs/ZONE_NAMES.md](docs/ZONE_NAMES.md).

## Music Streamer playlist

Paste any Spotify link and press **Tune**. The hub saves it in `spotify_playlist.json` next to the script and loads it on every device when it starts. **Reset** deletes that file and returns to the default playlist. The file is personal, so it is listed in `.gitignore`.

## Steam games

The Steam Games card reads your Steam library files with `steam_games.lua`. Install `lupa` (included in `requirements.txt`) to run the Lua script, otherwise a built-in Python scanner gives the same list. Tap **Launch** and the game starts on the PC. The list loads when the card is opened and refreshes with **Rescan**.

## Settings

Defaults work for most setups. Override them with environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `5010` | Dashboard web port |
| `OPENRGB_HOST` | `127.0.0.1` | Where the OpenRGB SDK server runs |
| `OPENRGB_PORT` | `6742` | OpenRGB SDK server port |
| `LHM_URL` | `http://localhost:8085/data.json` | LibreHardwareMonitor web server |
| `UPDATE_REPO` | `skydev1975-coder/Stealth_RemoteDashHub` | `user/repo` on GitHub. Only used when you click **Check for updates**; it reads the latest release and installs nothing. Tag each release like `v1.0.13` (the `APP_VERSION` at the top of `Stealth_RDH.py`). |
| `SECRET_KEY` | random each start | Flask secret key |

PowerShell example: `$env:PORT = 8080; python Stealth_RDH.py`

## Project layout

```
Stealth_RDH/
  Stealth_RDH.py            the whole app (server and web page)
  Stealth_RDH.ico           the tray icon as a file (for shortcuts)
  LICENSE                   MIT License
  steam_games.lua           Steam library scanner (optional file, a copy is built in)
  requirements.txt          Python packages
  zone_names.example.json   example of the header names file
  docs/
    INSTALL.md                Windows, Linux and Mac setup
    ZONE_NAMES.md             naming headers, by hand or in the app
    LIBREHARDWAREMONITOR.md   LibreHardwareMonitor setup and temperature fix
    ADDING_A_THEME.md         build more themes from Stealth Shadow
    TROUBLESHOOTING.md        common problems
```

## Security

The dashboard has **no login**. Anyone who can reach its port can change your lights and launch Steam games on your PC. Use it on a trusted home network only, and never forward the port to the internet.

The page loads Tailwind CSS and Socket.IO from public CDNs, so the browser needs internet access for it to look right.

## Support

If you find Stealth Remote Dash Hub useful, you can support development:

- ☕ [Buy Me a Coffee](https://buymeacoffee.com/skydev1975n)
- 💳 [Donate by card (Square)](https://square.link/u/V0XEInQx)
- ₿ Bitcoin: `3KTYCLkBbWiJEiszsNtQheNNH8Gmxtk2LE`

Bug reports and ideas are welcome as a [GitHub issue](https://github.com/skydev1975-coder/Stealth_RemoteDashHub/issues).

## Credits

[OpenRGB](https://openrgb.org), [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor), [openrgb-python](https://github.com/jath03/openrgb-python), [Flask](https://flask.palletsprojects.com) and [Flask-SocketIO](https://flask-socketio.readthedocs.io), [psutil](https://github.com/giampaolo/psutil), [lupa](https://github.com/scoder/lupa), [wttr.in](https://wttr.in), [Tailwind CSS](https://tailwindcss.com), [Socket.IO](https://socket.io).

## License

Released under the [MIT License](LICENSE).

## Anti Ripple has moved

The Anti Ripple website moved from Wix to GitHub Pages. Its new home is **[antiripple.github.io](https://antiripple.github.io)**, where you'll find every skyDev app, project pages and support links. The old Wix address forwards there.

---

<sub>Made by **skyDev** · [Anti Ripple](https://antiripple.github.io) · [Project page](https://antiripple.github.io/apps/stealth-rdh.html) · [Support skyDev](https://antiripple.github.io/support.html)</sub>

**[Get more apps on App Hub](https://antiripple.github.io/hub/)**

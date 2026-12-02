# Troubleshooting

## The page loads but looks unstyled
The page loads Tailwind CSS and Socket.IO from CDNs. Check the device has internet access and no blocker is stopping `cdn.tailwindcss.com` or `cdnjs.cloudflare.com`.

## The status never shows "Online & Syncing" / no devices listed
OpenRGB's SDK server is not reachable. In OpenRGB open the **SDK Server** tab and click **Start Server** (or run `openrgb --server`). The default address is `127.0.0.1:6742`; change it with `OPENRGB_HOST` and `OPENRGB_PORT` if OpenRGB runs elsewhere. Reload the dashboard afterward.

## A device is missing from Devices & Zones
It does not appear in OpenRGB either. Fix it there first (run OpenRGB as Administrator, install its udev rules on Linux, check the device is supported), then press **Sync Rig** on the dashboard.

## The color changes the wrong header
Check the **Target** label at the top of the openRGB Hub card, and the highlighted Target button in the list. Choosing a zone changes only that zone, **Whole device** changes every zone on that device, and **All Devices & Headers** changes everything.

## Sensors are empty (CPU, GPU, fans)
LibreHardwareMonitor is not running, or its web server is off. See [LIBREHARDWAREMONITOR.md](LIBREHARDWAREMONITOR.md). Open `http://localhost:8085/data.json` to check.

## Drive shows N/A for temperature
See "If a drive shows N/A" in [LIBREHARDWAREMONITOR.md](LIBREHARDWAREMONITOR.md).

## A new USB drive did not appear in Storage
The list refreshes about every 2 seconds while the System Sensor card is visible. If the card is hidden or the browser tab is in the background, polling is paused and it catches up when you return.

## Steam Games says "Steam folder not found"
Steam is not installed in a standard place. On Windows the script reads the install path from the registry, so run Steam once and try **Rescan**. On Linux it checks `~/.steam/steam` and `~/.local/share/Steam`.

## Steam Games engine says "Python (pip install lupa to use Lua)"
`lupa` is not installed. Everything works, the list is just read by the built-in Python scanner. Install it with `pip install lupa` to use the Lua script.

## My phone cannot open the dashboard
- Phone and PC must be on the same network.
- Use the PC's IP address, not `localhost`.
- Allow the port through the firewall (see [INSTALL.md](INSTALL.md)).
- If port 5010 is taken, start with another one: `PORT=8080 python Stealth_RDH.py` (PowerShell: `$env:PORT = 8080`).

## Header names are not saving
The folder holding `Stealth_RDH.py` must be writable, because `zone_names.json` is saved there. The terminal prints `[Zone names] could not save` if it fails. Also check OpenRGB is connected: names are only saved for hardware OpenRGB reports.

## Reset everything about the layout
Click **Reset Dashboard** in the header card. This clears the saved card order, sizes and hidden cards for this browser only.

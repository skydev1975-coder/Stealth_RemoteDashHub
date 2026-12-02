# Install

## What you need

| Item | Why | Required |
|---|---|---|
| Python 3.9+ | runs the dashboard | yes |
| Python packages (`requirements.txt`) | Flask, OpenRGB client, sensors | yes |
| [OpenRGB](https://openrgb.org) | lighting control | for lighting |
| [LibreHardwareMonitor](LIBREHARDWAREMONITOR.md) | sensors and drive temperatures | for sensors |
| Steam | the Steam Games card | optional |
| `lupa` package | runs `steam_games.lua` (otherwise a Python scanner is used) | optional |
| `nvidia-ml-py` package | NVIDIA GPU stats | optional |

## Windows

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python Stealth_RDH.py
```

Open `http://localhost:5010`.

### Open it from your phone

1. Find the PC's address with `ipconfig` (the IPv4 address, for example `192.168.1.50`).
2. On the phone, on the same Wi-Fi, open `http://192.168.1.50:5010`.
3. If it will not load, allow Python through Windows Firewall for private networks, or run once as Administrator:
   `netsh advfirewall firewall add rule name="Stealth Remote Dash Hub" dir=in action=allow protocol=TCP localport=5010 profile=private`

### Start it with Windows (optional)

Put a shortcut to `venv\Scripts\pythonw.exe Stealth_RDH.py` (start in the project folder) in `shell:startup`.

## Linux (Debian, Ubuntu, Linux Mint)

```bash
sudo apt install python3 python3-venv python3-pip
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python Stealth_RDH.py
```

- Start OpenRGB with `openrgb --server`, and install OpenRGB's udev rules so it can reach your devices.
- To open the page from another device: `sudo ufw allow 5010`.
- LibreHardwareMonitor and PowerShell are Windows-only, so the sensor readings, RAM details and drive temperatures will be empty on Linux. Lighting, Steam, media and weather work.

## Mac

Same steps as Linux. OpenRGB support depends on your hardware, and sensors are not available.

## First run checklist

1. OpenRGB is running and its SDK server is started. The status dot on the dashboard reads **Online & Syncing**.
2. LibreHardwareMonitor is running as Administrator with the web server on (see [LIBREHARDWAREMONITOR.md](LIBREHARDWAREMONITOR.md)).
3. `http://localhost:5010` opens, and the **openRGB Hub** card lists your devices.

Problems? See [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

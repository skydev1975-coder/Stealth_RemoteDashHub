# LibreHardwareMonitor (sensors and drive temperatures)

Stealth Remote Dash Hub reads CPU, GPU, memory, fan and **drive temperature** values from [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) through its built-in web server.

## Temperature fix

For correct temperature readings, use the LibreHardwareMonitor build from this project's repository instead of the stock release:

**https://github.com/skydev1975-coder/LibreHardwareMonitor**


Download it from that repository's releases page (or build it from source), then follow the steps below.

## Set it up

1. Start LibreHardwareMonitor **as Administrator** (right-click, Run as administrator). Without admin rights many sensors, especially drive temperatures, are not available.
2. Open **Options > Remote Web Server** and tick **Run**.
3. Leave the port at **8085**. If you change it, set `LHM_URL` before starting the dashboard, for example `http://localhost:9000/data.json`.
4. Check it works: open `http://localhost:8085/data.json` in a browser. You should see a block of JSON with your hardware in it.
5. Optional: in Options, tick **Start Minimized** and **Run On Windows Startup** so it is always available.

## What the dashboard uses

- **CPU, GPU, memory, fans**: the usual sensors under each hardware item.
- **Storage card**: each drive's `Temperature` sensor. LibreHardwareMonitor reports drives by model name (for example `Samsung SSD 970 EVO Plus`). The dashboard finds which drive letter belongs to which model with a quick PowerShell lookup, repeated only when the set of connected drives changes, and shows `Drive C: 41 °C`.
- A drive that LibreHardwareMonitor does not report a temperature for shows `N/A`.

## If a drive shows N/A

1. Confirm LibreHardwareMonitor runs as Administrator.
2. Open `http://localhost:8085/data.json` and search for the drive's model name. Check it has a `Temperature` sensor under it.
3. If the model name there is very different from the name Windows shows in Disk Management, the drive letter cannot be matched. Open an issue and include that part of the JSON.

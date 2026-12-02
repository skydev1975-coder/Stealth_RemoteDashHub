# Naming your headers (zones)

OpenRGB calls each lighting output on a device a **zone**. A motherboard might have three addressable headers, which show up as `JARGB1`, `JARGB2`, `JARGB3` (the exact names depend on your board). It is easy to forget which one is plugged into what, so you can give each a name like **Fans**, **Reservoir** or **Radiator**.

## Rename in the dashboard

1. Open the **openRGB Hub** card.
2. Find the device (for example your motherboard) under **Devices & Zones**.
3. Tap the pencil next to a zone, type a name (up to 24 characters) and press **Save** or Enter.
4. To go back to the default name, clear the box and save.

The name replaces the zone name in the list. The original OpenRGB name stays visible underneath in small text, and the card's Target label uses your name too (for example `Target: Fans`).

## Edit the file by hand

Names are stored in `zone_names.json`, in the same folder as `Stealth_RDH.py`. The dashboard creates it the first time you save a name. You can also create it yourself, starting from `zone_names.example.json`.

```json
{
  "ASUS ROG STRIX B550-F GAMING": {
    "JARGB1": "Fans",
    "JARGB2": "Reservoir",
    "JARGB3": "Radiator"
  }
}
```

- The outer key is the **device name** exactly as the dashboard lists it.
- The inner key is the **zone name** exactly as the dashboard shows it in small text under your label.
- The value is the name you want (24 characters max).
- If you have two devices with the same name (for example two identical RAM sticks), the second one is listed as `Name #2` and uses that as its key.
- Reload the dashboard page after editing the file.

## How it works

- The file lives on the PC, so your phone, tablet and desktop all show the same names.
- The dashboard only saves names for hardware OpenRGB currently reports, so typos cannot create junk entries. Names you add by hand for hardware that is not connected right now are kept.
- Do not commit your own `zone_names.json` to git. It is already in `.gitignore`.
- If your motherboard names change after an OpenRGB update, the old names stop matching. Rename the zones again or update the keys in the file.

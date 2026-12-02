# Adding a theme

The project ships with one theme, **Stealth Shadow**. It is the quality standard: any new theme should look and behave as well as this one on a phone and on a desktop.

## Where themes live

In `Stealth_RDH.py`, inside the page's script, look for `UI_THEMES`:

```js
const UI_THEMES = {
    stealth_shadow: { name: "Stealth Shadow", bodyBg: "#0a0a0a", cardBg: "#171717", innerBg: "#0a0a0a",
                      borderColor: "#525252", textColor: "#fafafa", subTextColor: "#a3a3a3",
                      defaultColor: "#737373", defaultBrightness: 60 }
};
const DEFAULT_THEME = 'stealth_shadow';
```

| Field | Controls |
|---|---|
| `name` | Text in the badge next to the title |
| `bodyBg` | Page background |
| `cardBg` | Card background (`.theme-card`, header card) |
| `innerBg` | Boxes and inputs inside cards (`.card-inner`, `.card-input`) |
| `borderColor` | Card, box and badge borders |
| `textColor` / `subTextColor` | Main text / badge text |
| `defaultColor`, `defaultBrightness` | Starting color and brightness shown in the openRGB Hub card (display only, nothing is sent to your hardware at load) |

`changeUITheme(key)` applies these values. The page calls `changeUITheme(DEFAULT_THEME)` when it loads.

## Steps

1. Add a new entry to `UI_THEMES` with a unique key.
2. Try it quickly by changing `DEFAULT_THEME` to your key.
3. To let people switch, add a picker in the header card and wire it up:
   ```html
   <select onchange="changeUITheme(this.value); localStorage.setItem('remotedash_theme', this.value)">
     <option value="stealth_shadow">Stealth Shadow</option>
     <option value="my_theme">My Theme</option>
   </select>
   ```
   and make the page start with the saved choice:
   `changeUITheme(localStorage.getItem('remotedash_theme') || DEFAULT_THEME);`
4. Run the checklist below.

## Know the limit

Themes recolor backgrounds, borders and text. Accent shades inside the page markup (buttons, badges, sliders, the Live Rig) use Tailwind's `neutral-*` grays, so a strongly colored theme will still show gray accents there. For a full recolor, replace those `neutral-*` classes with CSS variables that each theme sets. That change is best done once, in the Stealth Shadow base, before adding colorful themes.

## Quality checklist

- Looks right at 360 px wide (phone), in a narrow desktop window, and full width
- Card headers: title and Span / Hide stay readable in both cards that are shown and hidden
- Text and borders have enough contrast on every card, including the Live Rig and the Storage card
- The Live Rig glow is visible against the card background
- Hide / Show works on every card and survives a page reload
- Nothing in the theme depends on a file outside `Stealth_RDH.py`

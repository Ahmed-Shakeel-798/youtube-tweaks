# YouTube Tweaks

A small Chrome extension that lets you choose how many videos YouTube shows per row, and recolour YouTube with a set of dark and light themes, all from one cute popup.

![The popup in Lavender, Sage, Cream and Blush](docs/popup-themes.png)

## Features

- **Videos per row:** a slider from 2 to 10. YouTube's grid updates instantly, with no page reload.
- **Themes:** Default (YouTube's own colours), two dark themes (Lavender, Sage) and five light ones (Lavender Light, Cream, Blush, Mustard, Coral). The popup recolours itself to match.
- **Remembers your choices** across browser restarts, and across computers if Chrome sync is on.
- **Custom knob:** drop a `custom-knob.png` into the folder to use your own image as the slider knob (it's git-ignored).
- **No tracking, no network requests.** The only permission it asks for is `storage`.

## Install

The extension isn't on the Chrome Web Store, so you load it from this folder:

1. Clone the repo:
   ```bash
   git clone https://github.com/Ahmed-Shakeel-798/youtube-tweaks.git
   ```
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the cloned folder.
4. Pin **YouTube Tweaks** from the puzzle-piece menu, open YouTube, and click the icon.

The themes recolour YouTube's **dark** mode, so keep YouTube's appearance set to Dark. The light themes turn that into a light page for you.

To update, run `git pull`, click the reload icon on the extension's card in `chrome://extensions`, then refresh any open YouTube tabs.

## How it works

The extension has two parts that never talk to each other directly. They share settings through `chrome.storage`:

```
popup (slider + swatches) ──writes──▶ chrome.storage ──onChanged──▶ content.js in every YouTube tab
```

- **Videos per row:** YouTube sizes its grid from a CSS variable, `--ytd-rich-grid-items-per-row`. `content.js` injects a `<style>` tag that overrides it with `!important`.
- **Themes:** YouTube colours everything through CSS variables, but many of them have hashed names (like `--t3e41d7b17b187f69`) that change whenever YouTube rebuilds its CSS. So instead of matching names, `content.js` **matches values**. It scans YouTube's stylesheets for variables set to known dark-mode colours (`#0f0f0f` background, `#f1f1f1` text, and so on), and overrides each one with the theme's colour, using YouTube's own selector. See-through colours keep their transparency. It rescans when YouTube loads more CSS.

## Project structure

| File | What it does |
|---|---|
| `manifest.json` | Extension config: permissions, popup, and which scripts run on youtube.com |
| `content.js` | Runs inside YouTube: applies the column count and the theme |
| `themes.js` | Theme colours, shared by `content.js` and the popup |
| `popup.html` / `popup.js` | The toolbar popup: slider, theme swatches |
| `icons/` | Extension icon and the knob face (`knob.svg`) |

## Known limitations

- YouTube changes its markup and CSS often, so parts of a theme can stop applying after a YouTube update.
- Light themes are a remap of dark mode, so a few spots may still look dark. Ambient mode's glow behind the video is turned off on light themes for this reason.

---

A personal project, not affiliated with or endorsed by YouTube or Google.

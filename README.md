# Shorts Control

<img src="icon128.png" alt="" width="80" height="80" align="right">

A Chrome extension that automatically advances to the next YouTube Short when the current one finishes. The toolbar popup lets you toggle auto-scroll, change playback speed, and control the current Short.

**[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/shorts-control/gibeidifnfgnjopggackljliodlhbhlh)** · [Load from source](#load-from-source)

## Features

- **Auto-scroll** advances through Shorts and can be turned off in the toolbar popup.
- **Playback speed** carries across Shorts, with presets at 0.5×, 1×, 1.5×, and 2×.
- **Playback controls** let you play or pause and jump to the previous or next Short.
- **Separate window** opens the current Short in a compact Chrome window with a simplified YouTube layout.

Open an individual Short and click the Shorts Control icon in the Chrome toolbar. Auto-scroll is enabled by default, and the popup supports English and Russian.

## How it works

Shorts Control uses Manifest V3 and plain JavaScript. YouTube can keep multiple video elements mounted while navigating the Shorts feed. The extension looks for the active player and updates its video listeners when YouTube changes the page or replaces the player.

A looping HTML video may never emit `ended`. To advance the feed, the extension also looks for playback jumping back to the start and uses a timer near the end of the video. Player discovery and navigation depend on YouTube's page structure and may need updates when YouTube changes it.

| File | Role |
| --- | --- |
| [`manifest.json`](manifest.json) | Declares the toolbar popup, Chrome permissions, and scripts that run on YouTube. |
| [`popup.html`](popup.html) and [`popup.js`](popup.js) | Render the controls, save preferences, and send playback commands to the active tab. |
| [`content.js`](content.js) | Runs in Chrome's isolated world and mirrors preferences from `chrome.storage.sync` to the page's `localStorage`. |
| [`injected.js`](injected.js) | Runs in YouTube's page context and handles player detection, playback events, and navigation. |

Chrome stores the auto-scroll and speed preferences in `chrome.storage.sync`. The extension has no backend or analytics.

## Load from source

The extension runs directly from the repository with no dependency installation or build step.

1. Clone the repository.

   ```bash
   git clone https://github.com/rodionchch/shorts-control.git
   ```

2. Open `chrome://extensions` in Chrome and enable **Developer mode**.
3. Click **Load unpacked** and select the cloned `shorts-control` folder containing `manifest.json`.
4. Open [YouTube Shorts](https://www.youtube.com/shorts) and click **Shorts Control** in the Chrome toolbar or the Extensions menu.

After editing a content script, reload the extension in `chrome://extensions` and refresh the YouTube tab.

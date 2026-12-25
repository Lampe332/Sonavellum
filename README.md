<div align="center">

# Sonavellum

**A prettier Audible Cloud Player with ten themes, a sleep timer and a full-screen view.**

<img src="images/player.png" width="860" alt="The Sonavellum player in the Crane Lake theme: book cover on the left, title and author beside it, playback controls and chapter progress along the bottom">

**[Download the latest version](https://github.com/Lampe332/Sonavellum/releases/latest)**

For Chrome, Edge, Brave and other Chromium browsers. No Firefox version.

</div>

| Sleep timer | Full screen | Ten themes |
|:---|:---|:---|
| ![The sleep timer dialog with buttons from 1 to 90 minutes and an End of chapter button](images/sleep-timer.png) | ![The full-screen view in the Polar Night theme: cover, title and chapter progress under northern lights](images/full-screen.png) | ![The settings page with a live preview of the player and the ten themes in a row](images/settings.png) |
| Fades out, pauses and jumps back 30 seconds, so you don't lose your place. | Just the cover, the title and the time left in the chapter. | Drawn scenes with a little movement, which you can switch off. |

## Install

1. Download the ZIP from the [latest release](https://github.com/Lampe332/Sonavellum/releases/latest) and unzip it into a folder you will keep.
2. Open `chrome://extensions/` (or `edge://`, `brave://`) and turn on **Developer mode**.
3. Click **Load unpacked** and choose the folder that contains `manifest.json`.
4. Open a book in the Audible web player, or reload the tab if it was already open.

To update, replace the files in that folder, click **Reload** on the extension card and reload the player.

## Shortcuts

| <kbd>Space</kbd> | <kbd>←</kbd> <kbd>→</kbd> | <kbd>↑</kbd> <kbd>↓</kbd> | <kbd>M</kbd> | <kbd>F</kbd> | <kbd>Esc</kbd> |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Pause or play | 30 seconds | Chapter | Mute | Full screen | Leave full screen |

## Good to know

- Works on 16 Audible sites, including .com, .co.uk and .de, in English and German.
- The timer can run late if the tab or computer goes to sleep.
- It doesn't download books. If Audible rebuilds its player, parts can break until I update it.
- No server, ads or analytics. Your settings stay in your browser. [Privacy policy](PRIVACY.md)

Found a problem? [Open an issue](https://github.com/Lampe332/Sonavellum/issues), but leave out account details because issues are public.

<sub>[GPL-3.0](LICENSE). Font: Instrument Serif, [OFL](https://openfontlicense.org/). Volume slider idea: [Audible Audio Control](https://chromewebstore.google.com/detail/audible-audio-control/djbhnpbemmoeenglcdojbkmpdmlcgeoi). Not affiliated with Audible or Amazon.</sub>

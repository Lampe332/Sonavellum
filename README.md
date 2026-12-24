# Sonavellum

A browser extension that gives the Audible Cloud Player a big cover, ten illustrated themes, a sleep timer that fades out and a full-screen view.

![The Sonavellum player in the Crane Lake theme: book cover on the left, title and author beside it, playback controls and chapter progress along the bottom](images/player.png)

**[Download the latest version](https://github.com/Lampe332/Sonavellum/releases/latest)** and see [Install](#install). It is made for Chromium browsers such as Brave, Chrome and Edge, and tested mostly in Brave. There is no Firefox version.

## Sleep timer

Click the moon and pick 1 to 90 minutes, or the end of the chapter. The volume drops over the last 20 seconds. Then the book pauses and jumps back 30 seconds, so you don't lose the last sentence you heard.

Still awake? Click the moon again to add 5 or 10 minutes. The timer survives a page reload. Minutes keep counting while the book is paused; the end-of-chapter timer waits for the book.

![The sleep timer dialog with buttons from 1 to 90 minutes and an End of chapter button](images/sleep-timer.png)

## Full screen

Full screen shows the cover, the title and a thin line with the time left in the chapter. The controls fade after 4.5 or 10 seconds, or stay visible if you prefer. Move the mouse, tap or press a key to bring them back. Your display stays on while the book plays.

![The full-screen view in the Polar Night theme: cover, title and chapter progress under northern lights, with the controls hidden](images/full-screen.png)

## Themes and settings

Crane Lake, Polar Night, Star Atlas, Saffron Sea, Wild Poppy, Lantern Rain, Afterglow, Lemon Coast, Crimson Gate and Emerald Falls. Each one is a drawn scene with its own colors and a little movement. You can switch the movement off, and it stays off if your system asks for reduced motion.

Settings has a live preview, so you see a theme before you go back to your book. The extension speaks English and German.

![The settings page with a live preview of the player, the ten themes in a row and options for motion and full screen](images/settings.png)

## Install

1. Download `Sonavellum-1.13.0.zip` from the [latest release](https://github.com/Lampe332/Sonavellum/releases/latest).
2. Unzip it into a folder you will keep. The browser loads the extension from there every time.
3. Open `brave://extensions/`, `chrome://extensions/` or `edge://extensions/` and turn on **Developer mode**.
4. Click **Load unpacked** and choose the folder that contains `manifest.json`.
5. Start a book in the Audible web player. If the player was already open, reload the tab once.

To update, replace the files in that same folder, click **Reload** on the extension card and reload the player. Your settings stay.

## Keys

| Key | What it does |
|---|---|
| Space | Pause or play |
| Left, Right | Back or forward 30 seconds |
| Up, Down | Change chapter |
| M | Mute or unmute |
| F | Open or close full screen |
| Esc | Leave full screen |

Sonavellum adds M and F. Space and the arrows are Audible's own. The mouse wheel over the volume slider changes the volume, and each Audible site remembers its own level.

If you want the original player back, click **Audible view**. **Open Sonavellum** switches back.

## Supported Audible sites

audible.com, .co.uk, .de, .fr, .it, .es, .nl, .se, .pl, .ca, .com.au, .in, .co.jp, .com.br, .com.mx and .com.tr.

## Known limits

- If the tab or the computer goes to sleep, or the computer is very busy, the timer can stop the book late. Keeping the Audible tab in front helps.
- When the chapter changes in a background tab, the end-of-chapter timer can need up to two minutes to learn where the new chapter ends.
- Sonavellum changes how the player looks and adds controls. It doesn't download books, and sign-in, playback and audio formats still come from Audible. If Audible rebuilds its player, parts of the extension can break until it is updated.

## Privacy

The only browser permission it asks for is `storage`, and it runs only on Audible's web player pages. It has no server, ads or analytics. Your settings, your volume and a running timer stay in your browser. In full screen, the browser may load the cover again from Audible's image provider. More in the [privacy policy](PRIVACY.md).

## Help

[Open an issue](https://github.com/Lampe332/Sonavellum/issues) with your browser version, your Audible site and the steps that lead to the problem. Issues are public, so leave out account details, cookies and anything about your listening you want to keep private.

## Credits

[Audible Audio Control](https://chromewebstore.google.com/detail/audible-audio-control/djbhnpbemmoeenglcdojbkmpdmlcgeoi) gave me the idea for the volume slider. Titles are set in Instrument Serif, which ships with its [OFL license](https://openfontlicense.org/). The screenshots show a made-up book in a local test player.

Sonavellum is an independent project, not affiliated with Audible or Amazon.

## License

Sonavellum is free software under the [GPL-3.0](LICENSE). The bundled font Instrument Serif keeps its own OFL license.

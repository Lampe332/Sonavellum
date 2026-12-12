# Sonavellum privacy

Version 1.7.0 · December 12, 2026

Sonavellum personalizes the Audible Cloud Player. Processing takes place in your browser.

## What the extension uses

On supported Audible web player pages, Sonavellum reads the book title, author, cover, chapter and playback controls that Audible displays. It uses the page's audio element to adjust volume, mute and pause playback. The player can display a blurred copy of the cover, which may cause the browser to request the image again from Audible's image provider.

The extension responds to pointer, focus and keyboard events to reveal controls in full screen. It does not record those events, store a list of titles, read account credentials or request browser history.

## What stays on your device

- Your language, theme, motion, backdrop and auto-hide settings stay in local extension storage in this browser profile until changed or uninstalled. Sonavellum can import an older Hörraum theme from the Audible site's local storage.
- Volume and mute are saved in the local storage of each Audible site. Scripts on that site can access those settings. They can remain after uninstalling the extension.
- Your choice of Audible view is stored in the site's session storage for the tab.
- The sleep timer keeps a deadline in memory for the current player. It expires, or is cleared when canceled, when you switch to Audible view, reload or close the page.

## Sharing and limited use

Sonavellum has no developer server, advertising, analytics or remotely hosted extension code. The developer does not receive your book details, preferences or listening history. Audible and its service providers handle images, playback, authentication and their own site traffic.

Sonavellum uses player information solely to display and control the audiobook in your browser. Its use of information complies with the Chrome Web Store User Data Policy, including the Limited Use requirements. The developer does not sell this information, use it for advertising or credit decisions, or transfer it to data brokers.

## Your choices

Change preferences in Settings. Uninstalling removes extension storage. To remove volume, mute and legacy theme settings, clear site data for the relevant Audible site. This may sign you out. Close the player tab to end its session.

## Contact

Use [Sonavellum support](https://github.com/Lampe332/Sonavellum/issues). Issues are public. Please omit account details and private listening information.

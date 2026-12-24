# Sonavellum privacy

Version 1.13.0 · December 24, 2026

Sonavellum personalizes the Audible Cloud Player. Processing takes place in your browser.

## What the extension uses

On supported Audible web player pages, Sonavellum reads the book title, author, cover, current chapter, time left, position in the chapter and playback controls that Audible displays. It uses the page's audio element to adjust volume, mute and pause playback. When the sleep timer ends, it lowers the volume, then presses Audible's own buttons for pause and 30 seconds back. If a button does not respond, it pauses or rewinds the audio directly. The player can display a blurred copy of the cover, which may cause the browser to request the image again from Audible's image provider.

The extension responds to pointer, focus, mouse wheel and keyboard events to reveal controls in full screen, change the volume and run its keyboard shortcuts. In full screen, it asks the browser to keep the display on while the book plays. It does not record any of this, store a list of titles, read account credentials or request browser history.

## What stays on your device

- Your language, Audible site, theme, motion, backdrop and auto-hide settings stay in local extension storage in this browser profile until changed or uninstalled. The language follows your browser unless you choose one. The library link opens the selected Audible site only when you click it. Sonavellum can import an older Hörraum theme from the Audible site's local storage.
- Volume and mute are saved in the local storage of each Audible site. Scripts on that site can access those settings. They can remain after uninstalling the extension.
- Your choice of Audible view is stored in the site's session storage for the tab.
- A running sleep timer is stored in the site's session storage for the tab, so it survives a reload. It is removed when it ends, when you cancel it, when you switch to Audible view or when you close the tab.

## Sharing and limited use

Sonavellum has no developer server, advertising, analytics or remotely hosted extension code. The developer does not receive your book details, preferences or listening history. Audible and its service providers handle images, playback, authentication and their own site traffic.

Sonavellum uses player information solely to display and control the audiobook in your browser. Its use of information complies with the Chrome Web Store User Data Policy, including the Limited Use requirements. The developer does not sell this information, use it for advertising or credit decisions, or transfer it to data brokers.

## Your choices

Change preferences in Settings. Uninstalling removes extension storage. To remove volume, mute and legacy theme settings, clear site data for the relevant Audible site. This may sign you out. Close the player tab to end its session.

## Contact

Use [Sonavellum support](https://github.com/Lampe332/Sonavellum/issues). Issues are public. Please omit account details and private listening information.

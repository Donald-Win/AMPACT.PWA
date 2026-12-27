# AMPACT Selector

**Built by a Lineman for Linemen**

A fast, simple tool for finding the correct AMPACT wedge connector part number in the field. Select your two conductors and get your result instantly — no internet required once installed.

---

## Installing the App

Installing puts the app on your home screen so it works just like a regular app, even offline.

### Android (Chrome)
1. Open the app in Chrome
2. Tap the green **Install App** button at the bottom of the screen
3. Tap **Install** to confirm
4. The app will appear on your home screen

> If the Install App button isn't showing, tap the **three dots** (⋮) in the top right corner of Chrome and select **Add to Home Screen**

### iPhone / iPad (Safari)
1. Open the app in **Safari** — it must be Safari, not Chrome
2. Tap the **Share** button at the bottom of the screen (the box with an arrow pointing up)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add** in the top right corner
5. The app will appear on your home screen

---

## How to Use

1. **Tap the Conductor A (Main) search box** and type the name of your main conductor
2. **Select it** from the list
3. **Tap the Conductor B (Tap) search box** and type your tap conductor
4. **Select it** from the list
5. Your result appears immediately — showing the part number and alpha code

The background colour changes to match the wedge colour, making it easy to confirm you have the right connector.

**To start a new search**, tap **Clear Selection**.

### Reverse Lookup

Tap **Reverse Lookup** (or long-press the app icon on Android and choose it) and enter an AMPACT code, either the long part number or the short alpha code. You can also type just the end of a part number (for example `602031-7`). The app lists every conductor pair that code fits. Pairs involving conductors you've hidden in Settings are left out, and the app tells you how many were hidden.

---

## Features

**Instant results** — Select both conductors and your part number appears immediately, no button to press.

**Colour-coded display** — The screen changes colour to match the wedge (Yellow, Blue, Red, White) so you can double-check at a glance.

**Works offline** — Once installed, the app works without any mobile data or Wi-Fi. Perfect for areas with no coverage. Every 14 days the app needs a brief connection to re-verify access.

**Smart search** — Start typing any part of the conductor name and the list filters as you go. You don't need to know the exact name.

**Sort options** — In Settings you can sort the conductor list by name, size, or material — whatever works best for how you search.

**Hide unused conductors** — If there are conductors you never work with, you can hide them in Settings to keep your list clean and fast.

**Show or hide diameters** — Toggle conductor sizes on or off in the search list, depending on your preference.

**Saves your preferences** — Your settings are remembered between sessions so you only have to set them up once.

---

## Settings

Tap the **gear icon** (⚙) in the top right corner to open Settings.

| Setting | What it does |
|---|---|
| **Sort by Name** | Conductors listed alphabetically |
| **Sort by Size** | Largest conductors listed first |
| **Sort by Material** | Grouped by Aluminium or Copper |
| **Show Diameters** | Toggle conductor sizes on/off in search list |
| **Hide Conductors** | Remove specific conductors from your search list |

---

## Tips for Field Use

- You don't need to type the full conductor name — a few letters is usually enough to find it
- The result screen is designed to be readable in bright sunlight
- If you lose mobile signal, the app keeps working normally
- If the app ever seems out of date, close it fully and reopen on Wi-Fi. When a new version is ready, an **Update Now** prompt appears — tap it to apply the update. **Settings → What's New** shows what changed

---

## Development

Styles are compiled from Tailwind (v3.4.17 standalone CLI, no Node needed) so the app works fully offline.

```
./build.sh
```

This downloads the CLI and the Inter font on first run, then writes `styles.css`. Commit `styles.css` and `fonts/`. Re-run it whenever you add or change Tailwind classes in `index.html` or `app.js`. Bump `APP_VERSION` in `app.js` and `CACHE_NAME` in `sw.js` together on every release.

---

## Access

Access to this application is granted at the sole discretion of Donald Win and may be revoked at any time. To request access, use the **Request access** form on the access screen in the app. It sends your Access ID with your company, name and location, so no email is needed.

---

## Copyright

**Copyright © 2026 Donald Win. All rights reserved.**

No part of this software or its database may be reproduced, distributed, or transmitted in any form or by any means without the prior written permission of the author.

---

*Not to be used as a hammer*


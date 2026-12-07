# Cycles

**A journey to outer worlds.** Every planet counts its own years (one rotation around its sun). Enter your birthday, choose a desired age, and Cycles calculates the exoplanets where you will turn exactly that age.

![Cycles on a phone: start screen, birthday dial and a planet](docs/screens.png)

Cycles is based on the concept "Exoplanetary Birthday" by Dr. Tobias Beuchert, Dr. Bernhard Goodwin and Chris Spatschek.

## Features

- **6,115 exoplanets** with a known orbit from the NASA Exoplanet Archive, plus Earth.
- **A short story per planet** – the journey there, the arrival, things like the chances of surviving..
- **3D views** of every planet with a gallery of the nearest matches.
- **Details** – sky map with magnifier, the planetary system, mass on a true scale, data table.
- **Installable as an app** on Android and iPhone, **works offline** once opened.
- **No tracking** – every information you enter stays local on your device.

**Get a Preview here:** https://chrisspatschek-sudo.github.io/cycles/

For Installing it as an app and offline use you need HTTPS.

Open Cycles once while you are online. After that, it also works without a connection.

## Install on your phone

### iPhone and iPad

1. Open the Cycles address in **Safari**.
2. Tap the **Share** button. On iOS 26, tap **•••** next to the address bar first, then **Share**.
3. Scroll down and tap **Add to Home Screen**.
   If you don't see it, scroll to the bottom, tap **Edit Actions** and add it.
4. On iOS 26, leave **Open as Web App** switched on.
5. Tap **Add**. Cycles now appears on your Home Screen with its own icon and opens full screen.

Good to know:
- Since iOS 16.4 you can also do this from Chrome or Edge on the iPhone, via their Share menu.
- The Home Screen app keeps its own storage, separate from Safari. Enter your birthday once more in the app.
- To remove it, touch and hold the icon, then tap **Remove App** (or **Delete Bookmark**).

### Android

1. Open the Cycles address in **Chrome**.
2. If Chrome shows an **Install** banner, tap it. Otherwise tap the **⋮** menu.
3. Tap **Add to home screen**, then **Install**.
   Depending on your Chrome version, the menu item is called **Install app** or **Install and create shortcut**.
4. Confirm. Cycles appears on your home screen and in the app drawer and opens full screen.

Good to know:
- **Samsung Internet:** tap the **≡** menu → **Add page to** → **Home screen**.
- **Firefox:** tap the **⋮** menu → **Add to home screen** (or **Install**).
- To remove it, touch and hold the icon and choose **Uninstall** or **Remove**.

### Desktop (optional)

- **Chrome and Edge:** click the install icon at the right end of the address bar.
- **Safari on macOS:** choose **File → Add to Dock**.

## Offline use

`index.html` contains everything: the catalogue, the 3D engine (three.js), the fonts and the Earth textures. When Cycles is served from a web server, the small service worker (`sw.js`) stores the app on the device, so it starts without a connection.

You can also just open `index.html` from your computer. It works the same, only without installing and offline caching.

## Updating the planet catalogue

In the app, open **The catalogue at a glance** and tap **Check for new planets**. Cycles asks the NASA Exoplanet Archive for planets discovered since the built-in snapshot and for corrected values. If NASA can't be reached, it tries a GitHub mirror and then jsDelivr. The update is stored on the device only.

## Privacy

- No accounts, cookies, analytics or tracking.
- Your birthday, the chosen age, your collection, your preferred view and any catalogue update are stored only in the browser's local storage, on your device.
- Opening Cycles contacts no third party: fonts and the 3D engine are built in.
- Only **Check for new planets** contacts the NASA Exoplanet Archive (and, as fallbacks, GitHub and jsDelivr).
- **About → Forget my data on this device** deletes everything Cycles has stored.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: code, styles, data, fonts, three.js and textures (about 2.8 MB) |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `sw.js` | Service worker for offline use |
| `icons/` | App icons (iPhone, Android, maskable Android icon) |
| `docs/screens.png` | Screenshot for this README |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `LICENSE` | MIT License |
| `THIRD_PARTY_NOTICES.md` | Licences and credits of the bundled components and data |

## Credits

Planet data: NASA Exoplanet Archive. Descriptions and star ages: Open Exoplanet Catalogue. Temperatures and modelled colours: Exoplanet Palette by jocarino. Earth imagery: NASA Blue Marble and Black Marble. 3D rendering: three.js. Fonts: Raleway and Source Sans 3. Details in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

All planet images are artistic visualizations for illustrative purposes only.

## Licence

© 2026 Dr. Tobias Beuchert, Dr. Bernhard Goodwin, Chris Spatschek. Released under the [MIT License](LICENSE).

# Nourish — mobile health app

Nourish is a small, private health and nutrition app. Log meals, water, movement
and sleep. Scan a meal photo. Search foods from around the world. See how your
day adds up.

All data stays in your own browser. There is no account and no server.

## Use the app

Open this link on your phone:

**https://yashascmgowda.github.io/Health-AI/**

### Install it on your phone

- **Android (Chrome):** open the link, tap the three-dot menu, then tap
  **Install app**.
- **iPhone or iPad (Safari):** open the link, tap **Share**, then tap
  **Add to Home Screen**.

The app then opens full screen, and your saved foods work without a connection.

## Download the files

1. Tap the green **Code** button on this page.
2. Tap **Download ZIP**.
3. Unzip the folder on your computer.

The app needs a web address to work. Opening `index.html` straight from the
folder does not work in most browsers, because they block the app from reading
`foods.json` from a local file. To run it from your computer, start a small
web server in the unzipped folder, then open the address it prints:

```bash
python -m http.server 8000
```

Then open `http://127.0.0.1:8000`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page shell and mobile meta tags |
| `app.js` | All app logic: diary, foods, search, scan, favourites |
| `styles.css` | Layout and design |
| `foods.json` | 80 reference foods with nutrition values |
| `manifest.webmanifest` | App name, icons and full-screen mode |
| `sw.js` | Offline support and updates |
| `icons/` | App icons for the home screen |

## Limits

- Nutrition values are reference estimates, not medical advice.
- The photo scanner knows 101 common dishes. It suggests a match; you confirm it.
- Packaged products come from Open Food Facts and are entered by contributors.
- Your diary lives in one browser. Clearing browser data deletes it.

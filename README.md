# Nourish — mobile health app

Nourish is a small, private health and nutrition app. Log meals, water, movement
and sleep. Scan a meal photo. Search foods from around the world. See how your
day adds up.

Each person signs in with their own account. All data stays in the browser on that device, and there is no server.

## Use the app

Open this link on your phone:

**https://yashascmgowda.github.io/Health-AI/**

### Install it on your phone

- **Android (Chrome):** open the link, tap the three-dot menu, then tap
  **Install app**.
- **iPhone or iPad (Safari):** open the link, tap **Share**, then tap
  **Add to Home Screen**.

The app then opens full screen, and your saved foods work without a connection.

## Your account

When you open Nourish for the first time, it asks you to create an account with
your name, an email and a password. Your diary, targets and favourites are saved
under that account in this browser only.

- Sign in again on the same browser to get your data back.
- A different browser or phone starts with an empty diary.
- You can make more than one account in the same browser. Each account keeps its
own data. Use **Sign out** on the profile page to switch between them.

### Sign in with Google

Google sign-in needs a free client ID from your own Google account. It is
already built in, and stays off until you add the ID:

1. Open <https://console.cloud.google.com/apis/credentials> and pick or create a
   project.
2. Click **Create credentials**, then **OAuth client ID**, then **Web
   application**.
3. Under **Authorized JavaScript origins**, add these lines:
   - `https://yashascmgowda.github.io`
   - `http://localhost:4173`
   - `http://127.0.0.1:4173`
4. Copy the client ID, which ends in `.apps.googleusercontent.com`.
5. Open `index.html` and paste it into the `google-signin-client_id` meta tag.

After that, **Continue with Google** appears above the email form. A Google
address that matches an email account opens that same account and its data.
Until the ID is added, the sign-in screen says that Google sign-in is not set up
yet.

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
- Accounts are local to one browser. They are not a server login, so anyone who
  can read that browser's saved data can read the diary. Do not keep sensitive
  information in it.
- Google sign-in proves which Google account you used. It does not move your data
  to another phone or browser, because there is still no server.

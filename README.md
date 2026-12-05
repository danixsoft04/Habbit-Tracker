# Discipline — Habit Tracker (GitHub Pages PWA)

This is a complete, installable Progressive Web App package. It is built with plain HTML, CSS and JavaScript — no Node.js, build tools, or backend required.

## Publish it with GitHub (quick method)

1. Sign in to GitHub and create a **new public repository** named `discipline`.
2. On the repository page, choose **Add file → Upload files**.
3. Upload **all the contents of this package** (not just the ZIP). Make sure `index.html`, `manifest.webmanifest`, and `service-worker.js` are at the repository's top level. Keep the `icons` folder and its three files.
4. Scroll down and press **Commit changes**.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Choose branch **main** and folder **/(root)**, then press **Save**.
8. Wait a minute or two. GitHub will show your website address, usually:
   `https://YOUR-GITHUB-USERNAME.github.io/discipline/`

## Install it on your Android phone

1. Open the published GitHub Pages address in **Google Chrome**.
2. Wait for the page to finish loading. If prompted, choose **Install app** or **Add to Home screen**.
3. If no prompt appears, open Chrome's three-dot menu and look for **Install app** or **Add to Home screen**.
4. Open **Discipline** from your home screen. It opens like an app and can work offline after the first successful load.

## Important data note

- Habits and check-ins are saved in the browser storage on the device where you use the app.
- The data does **not** automatically sync between phones or browsers.
- Use **Export backup** regularly. On a new phone, open the app and choose **Import backup**.
- Clearing Chrome's site data can erase the saved habits, so keep a backup.

## Updating the app

To change the app later, upload the replacement files to the same repository and commit the changes. If an older version remains visible, close and reopen the app while online. The service worker will update its cached files.

## Package contents

- `index.html` — the complete app
- `manifest.webmanifest` — app name, icon and install settings
- `service-worker.js` — offline caching
- `icons/` — app icons

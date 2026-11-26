# Best Chef Trainer – Tamil AI (PWA)

## Included
- `index.html`: Web app
- `manifest.json`: installable PWA metadata
- `sw.js`: offline app-shell cache
- `icons/`: PWA icons

## Deploy on HTTPS
This PWA must be served from HTTPS (or localhost for testing). Do not open `index.html` directly from the file manager.

### GitHub Pages
1. Create/open a GitHub repository.
2. Upload all files and the `icons` folder from this package to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the HTTPS site.
6. Open the published HTTPS URL in Chrome on Android.

### Install on Android
- Open the HTTPS site in Chrome.
- Use the app's **Install** prompt if shown, or Chrome menu → **Install app** / **Add to Home screen**.
- Confirm. The app icon will appear on your Home Screen.

## Important
- This package makes the existing web app installable and adds a basic offline shell cache.
- External Firebase and AI services still need their own configuration and internet access.
- Before public release, configure Firebase Authentication, Firestore and Storage security rules.
- Never put a private AI API key in client-side HTML/JavaScript.
- Publishing to Google Play requires a separate Android package/TWA workflow and Play Console account.

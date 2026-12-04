# LivePin

Real-time location sharing by Wolf Studio. No login or signup.

- **Web app:** https://puspendergmail-hub.github.io/livepin/ (GitHub Pages, from `index.html`)
- **Android APK:** built automatically by GitHub Actions. Download it from **Releases → latest → LivePin.apk**.
- **Backend:** Firebase Firestore. The security rules live in `firestore.rules`.

The Android app (`android/`) is a small WebView shell. It opens the hosted web app, asks for location permission, and opens WhatsApp, Telegram, SMS and Google Maps links in their own apps.

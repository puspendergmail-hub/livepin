# LivePin – Firebase Firestore setup

LivePin uses Firestore for real-time sharing. It needs **no login, no signup and no Firebase Authentication**.

## What you need
- A Google account and a free Firebase project (the Spark plan is enough).
- A free https website to host `LivePin.html`, such as Firebase Hosting or GitHub Pages. Phones only allow GPS on https pages, and the receiver needs a real web address to open.

You do **not** need Admin SDK keys or service-account files. Never put them in LivePin.

## Steps

1. **Create a project.** Open https://console.firebase.google.com → Add project → give it a name like `livepin` → you can turn Analytics off.
2. **Add a web app.** Project Overview → `</>` (Web) → name it `LivePin` → Register. Firebase shows a `firebaseConfig` object.
3. **Paste the config.** Open `LivePin.html`, find this line near the start of the main script:
   ```js
   const FIREBASE_CONFIG = null;
   ```
   Replace `null` with your config:
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "…",
     authDomain: "….firebaseapp.com",
     projectId: "…",
     storageBucket: "…",
     messagingSenderId: "…",
     appId: "…"
   };
   ```
   The web config is meant to be public. Security comes from the rules in step 5.
4. **Create the database.** Build → Firestore Database → Create database → **Production mode** → choose a nearby location (for India, `asia-south1` Mumbai).
5. **Publish the rules.** Firestore → **Rules** tab → delete everything → paste all of `firestore.rules` → **Publish**.
6. **Auto-delete old shares (recommended).** Firestore → **TTL** → Create policy → Collection group `shares`, timestamp field `expiresAt`. Firestore then deletes expired shares automatically, usually within about a day of expiry. Even before that, the rules already block reading or changing an expired share.
7. **Optional: lock the API key.** Google Cloud console → APIs & Services → Credentials → your Browser key → Website restrictions → add your hosting domain.
8. **Host it.** Upload the edited `LivePin.html` as `index.html` to your https hosting, then open it in Chrome. In Profile, "Cloud sync (Firebase)" should say **Connected**.

## How security works without accounts
| Requirement | How LivePin does it |
|---|---|
| Unpredictable links | Every share ID is a random 24-character token (about 142 bits). Nobody can list or search shares. |
| Only participants can see a location | A share can only be read by its exact ID, so only people who got the link can open it. |
| Nobody else can change a session | The sender's phone keeps a secret, and the database stores only its SHA-256 hash. Each update must reveal the current secret and set a new hash, so a secret that has already been revealed can't be reused. Receivers can't write. |
| Expiry enforced | Reads and writes are refused after `expiresAt`. The maximum is 8 hours. Expiry can't be extended. |
| Stop wipes data | Stopping sets `active: false` and must also clear the coordinates (the rules require this). |
| Consent | GPS starts only after the in-app explanation and the phone's own permission prompt. Reopening the app never resumes tracking. |

## Two-phone test checklist (please run this, I could not)
1. Phone A: Home → search a place → Confirm Location → Continue. The status should say "Synced · link is live".
2. Send the link (WhatsApp/Telegram/SMS) or show the QR code to Phone B. Phone B should open the map, ID and address.
3. Phone A: tap the broadcast icon → Allow & Share → send the new link → walk around. Phone B's blue dot should move within a few seconds.
4. Phone A: Stop Sharing. Phone B should show "Sharing stopped" right away.
5. Share with "15 min" and wait 15 minutes. Reopening the link should say "This link has expired".
6. Scan the QR code with Phone B's camera. It should open the same link.

If something fails, the status line under the sharing badge shows the reason, for example "Permission denied — check that firestore.rules is published…".

MASEMONEYBAG FREE REMOTE SOUNDBOARD
===================================
This is a static web app with Firebase Realtime Database as the free-tier remote link.
The phone uploads sounds and triggers them; the OBS Browser Source listens to the same room.

IMPORTANT LIMITS / SAFETY
- Free Spark plan includes 1 GB stored and 10 GB/month downloaded in Realtime Database (Firebase may change limits).
- Keep each sound file below 4 MB. Prefer short MP3 sounds to conserve database bandwidth.
- The room key is a secret-ish shared link. Anyone who knows it can control the board, so do not post it publicly.
- The database rules below allow authenticated anonymous users access to room nodes. This is a simple personal setup, not a hardened public service.
- This doesn't cost money when used within Firebase Spark no-cost quotas. Firebase can shut off database access if you exceed quotas; do not attach a billing account if your requirement is strictly free.

ONE-TIME SETUP
1) Open https://console.firebase.google.com/ and create a Firebase project. Skip Analytics if offered.
2) In Project settings > General > Your apps, add a Web app. Copy its firebaseConfig object values into firebase-config.js (preserve key names).
3) In Build > Authentication > Sign-in method, enable Anonymous.
4) In Build > Realtime Database, create a database. Choose a region. Open the Rules tab and paste contents of database.rules.json, then Publish.
   The databaseURL in firebase-config.js must exactly match the URL shown on the Realtime Database page.
5) Host this folder for free as a static site, e.g. GitHub Pages:
   - Create a GitHub repository, upload all 3 files (index.html, firebase-config.js, database.rules.json).
   - In repository Settings > Pages, choose deploy from branch and the main branch/root folder.
   - Wait for GitHub Pages to provide the https://... website address.

USAGE
6) Open your hosted website on the phone. Add #YOUR-PRIVATE-ROOM-KEY to the address, using a long random phrase/letters. Example format:
   https://YOUR-GITHUB-PAGES-URL/?mode=controller#your-long-private-room-key
7) Upload sounds to pads (tap empty pad), add pages with ADD PAGE. Press pads to play. Press currently playing pad again or STOP SOUND to stop.
8) On your OBS PC, add a Browser Source. URL:
   https://YOUR-GITHUB-PAGES-URL/?mode=obs#your-long-private-room-key
   Set width/height (e.g. 1920x1080), and ensure audio is enabled for the source. Page stays visually blank.
9) OBS needs to be open and online to receive remote triggers. Phone can be elsewhere with internet.

TROUBLESHOOTING
- If OBS doesn't autoplay sound: right-click the Browser Source > Interact, click once on its page, then try the phone controller again. Ensure Browser Source audio is enabled and routed to OBS.
- If Firebase says permission denied: check Anonymous sign-in is enabled and the database rules were published.
- If the sound board is offline/setup needed: verify firebase-config.js values and the databaseURL.
- Large audio files can exceed Firebase Realtime Database request limits or consume quotas. Keep files small and trim them first.

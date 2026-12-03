# Universal Nepal AI - Android app builder

Upload ALL files and folders in this zip to a new GitHub repository, then:
**Actions -> Build Android APK -> Run workflow**. After about 5-10 minutes, download
**UniversalNepalAI-APK** from the run's *Artifacts* section and install `UniversalNepalAI.apk` on the phone.

The phone app connects to the school computer running Universal Nepal AI
(start it with `set UNAI_HOST=0.0.0.0` then `run.bat`) on the same Wi-Fi.
In the app, enter the computer's address, e.g. `192.168.1.10:8765`.

Files (v1.5 — includes CDC Books screen):
- `.github/workflows/build-apk.yml` - the build instructions GitHub follows
- `capacitor.config.json` - app name and ID (np.universal.nepalai)
- `www/index.html` - the app's connect screen
- `www/books.html` - CDC textbooks Grade 1–10, open in one tap

Design by: Sanjay Khanal (जय संजय SK) 🕊️

# SAMS - Smart Attendance Management System (Android APK releases)

This public repository hosts the **Android APK releases** for SAMS. The application source
code is private; only installable APK builds and release notes are published here.

## Download the latest APK

[![Latest release](https://img.shields.io/github/v/release/maruyaofficial-code/SAMS-APK?label=latest%20APK)](https://github.com/maruyaofficial-code/SAMS-APK/releases/latest)

**Latest: v1.3.1** - [Download SAMS-1.3.1.apk](https://github.com/maruyaofficial-code/SAMS-APK/releases/download/v1.3.1/SAMS-1.3.1.apk)

All releases: [Releases page](https://github.com/maruyaofficial-code/SAMS-APK/releases)

| Version | APK | Notes |
| --- | --- | --- |
| v1.3.1 | [SAMS-1.3.1.apk](https://github.com/maruyaofficial-code/SAMS-APK/releases/download/v1.3.1/SAMS-1.3.1.apk) | License request contact form |
| v1.3.0 | [SAMS-1.3.0.apk](https://github.com/maruyaofficial-code/SAMS-APK/releases/download/v1.3.0/SAMS-1.3.0.apk) | Trial / Premium licensing |
| v1.2.2 | [SAMS-1.2.2.apk](https://github.com/maruyaofficial-code/SAMS-APK/releases/download/v1.2.2/SAMS-1.2.2.apk) | Login page cleanup and byline |
| v1.2.1 | [SAMS-1.2.1.apk](https://github.com/maruyaofficial-code/SAMS-APK/releases/download/v1.2.1/SAMS-1.2.1.apk) | kiosks.html kiosk entry page |
| v1.2.0 | [SAMS-1.2.0.apk](https://github.com/maruyaofficial-code/SAMS-APK/releases/download/v1.2.0/SAMS-1.2.0.apk) | First standalone offline APK |
| v1.1.0 | [SAMS-1.1.0.apk](https://github.com/maruyaofficial-code/SAMS-APK/releases/download/v1.1.0/SAMS-1.1.0.apk) | Legacy WebView shell (requires an external SAMS server) |

## Install

1. Download the APK on your Android phone (Android 8.0 or newer).
2. Open the file and allow "Install unknown apps" for your browser or file manager if asked.
3. Launch **SAMS** and sign in with the demo account:
   - Email: `admin@sams.app`
   - Password: `sams1234`
   Change it in **Settings -> Profile** after signing in.

v1.2.0 and newer are fully standalone and offline: no server, no Termux, no PC and no
network connection are required. Everything (web UI, face-recognition models, demo roster
and database) runs on the phone. v1.1.0 is an older shell that connects to a SAMS server
you run yourself.

## Features

- **Live Kiosk camera** - on-device face detection and matching with the bundled
  face-api.js models; works offline in the app's loopback secure context.
- **Photo scan** - pick a portrait from the gallery and run the same face pipeline.
- **Students and enrollment** - add, edit and remove students, capture up to 3 face samples,
  or keep a student for manual marking.
- **Attendance** - once-per-day or re-entry window, manual marking, undo, per-day filter,
  CSV export to `Downloads/SAMS/`.
- **Dashboard** - today's totals, weekly trend, department breakdown and recent check-ins.
- **Settings** - institution name, session label, match strictness, profile, password,
  reset demo data and license status.
- **Offline and private** - all data stays in the app's local storage on the phone;
  nothing is uploaded anywhere.

## Trial and Premium license

- Every installation starts with a **7-day free trial** of all features.
- When the trial ends, enter a Premium license key in **Settings -> License** to keep using
  SAMS. Keys are verified fully offline (no internet needed).
- Need a key? Open **Settings -> License -> Request a Premium license key** (also available
  on the trial-ended screen) and send the request to the developer, or email
  **rickyjohnreusora@gmail.com** directly.
- Premium activation is tied to the license key; keep it safe if you reinstall. Resetting
  demo data keeps your license; clearing app data or reinstalling starts a new trial.

## Release integrity

- Published APKs are signed with the SAMS release key:
  `7C:40:CE:FF:5A:67:6E:0C:D7:51:D1:62:48:EB:2E:CE:98:39:3E:B8:86:79:A0:7F:06:29:74:DF:90:BD:20:11`
  (SHA-256). Newer versions install as updates over older versions signed with this key.
- SHA-256 checksums for each APK are listed in the corresponding release notes.
- Package name: `app.sams.attendance`

## Support

For Premium licenses, bug reports or questions, contact **rickyjohnreusora@gmail.com**.
When reporting an issue, include the app version (shown in the APK filename / release tag)
and your Android version.

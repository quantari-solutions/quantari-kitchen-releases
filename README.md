# Quantari Kitchen — Android releases

Finished app files for the **Quantari Kitchen** staff app's in-app updates. **No code lives here** (the code
repository is private); this repository only holds:

- `latest.json` — the newest version: version number, download address, SHA-256 fingerprint of the file, size and
  what's new;
- `QuantariKitchen-<version>.apk` — that version's app file (only the newest one is kept).

Phones with Quantari Kitchen installed check `latest.json` and offer **Update** in Settings → App updates (and on
the sign-in screen). Before installing, the phone checks the file's SHA-256 and that it is signed with the same
key as the installed app, so a damaged or foreign file is never installed.

Files here are published by the "Android release" workflow of the private code repository. Please don't edit them
by hand. To install the app for the first time, download the APK and open it on the phone (allow installing from
this source when Android asks).

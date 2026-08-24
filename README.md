# healthe.ai — test builds

Android test builds of **healthe.ai**, a personal health tracker. This repository holds the
installable APKs only; the app's source is in a private repository.

## Download

**This link always points at the newest build:**

<https://github.com/dev-sri-org/healthe-ai-dist/releases/latest/download/healthe-ai.apk>

Open it on the device. Android will ask you to allow installs from your browser or file manager the
first time — that permission is per-app, and you can turn it back off afterwards.

Upgrading over an older build works in place; your data is on the server, not in the APK.

See [Releases](../../releases) for what changed in each build, along with a SHA-256 for the file.

## Before you install

- **These builds are signed with a debug key**, not a Play upload key. That is normal for
  sideloaded test builds. If Android ever refuses an upgrade with a signature error, uninstall the
  old copy first.
- The app checks for newer builds itself. **Me → App → Check** tells you which build you are on and
  offers the download when a newer one exists.
- Not distributed through Google Play, and not a medical device: it helps you keep track of your own
  health information. It does not diagnose, and it is not a substitute for your clinician.

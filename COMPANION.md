# Native background companion apps

[README](./README.md) / [Android](./ANDROID.md) / [Hosting](./HOSTING.md) / [Security](./SECURITY.md)

Regular web apps and PWAs are great until a phone screen turns off. The moment you lock your phone, Android and iOS freeze browser tabs, which makes things like a private family location circle, a lone worker check in app, or a live battery and geofence monitor basically impossible with a plain webpage.

Open Fabrica fixes this with **Companion apps**: native background runners that stay alive on Android phones (and other Open Fabrica devices), evaluate geofences and rules locally, queue events when you lose signal, and talk straight back to your parent Open Fabrica machine over encrypted P2P. No cloud backend, no port forwarding, and no Android Studio required.

## Two ways to run a companion app

You can pair phones in whichever way fits the person using it:

1. **Inside the Open Fabrica Android app (one QR scan):**
   Best for your own phone or devices that already run Open Fabrica. Open **Settings -> Companion apps -> Install companion app**, scan the pairing QR code with your camera, review the exact sensors and interval requested, and tap **Install and allow**.
2. **Export a standalone app (Android, Windows, Linux, or macOS):**
   Best for family members, coworkers, or extra PCs and Raspberry Pis that don't run Open Fabrica. Inside **Project Settings -> Companion**, click **Export app**, pick your platform (`Android .apk`, `Windows .exe`, `Linux x86_64`, `Linux ARM64`, or `macOS Apple Silicon .zip`), choose a name and icon color, and either click **Share via QR** (15 minute download link + scannable QR code) or **Download**.
   - **Android (.apk):** ~6 MB signed APK (APK Signature Scheme v2, 16 KB page aligned for Android 15+) using a persistent per-instance signing key, so re-exporting an updated version upgrades in place without losing state.
   - **Windows (.exe):** ~9 MB self contained background app with a custom colored system tray icon, native Windows toast notifications, a one click **Start on login** toggle, and a clean app window for opening your parent project's private web UI over P2P.
   - **Linux & macOS:** Self contained binary (or zipped `.app` bundle on macOS) with native desktop notifications and optional login autostart.

> Note: Because exported apps are signed locally instead of going through Google Play, Microsoft SmartScreen, or Apple Gatekeeper, your OS will show its normal first time "unknown app" prompt once during install or first launch.

## What companion apps can do

Just ask the assistant to build an app that needs background phone activity (for example: *"Build a private family tracker with Home and School geofences, low battery alerts, and an SOS button"*), or create a starter companion app directly under **Settings -> Companion** in any project.

- **Background collectors:** GPS location, battery/charging state, Wi-Fi signal, temperature, device health, ambient light, barometer, motion, proximity, compass, and online heartbeat.
- **Adaptive battery interval:** Slows down polling automatically when the phone battery drops below 20% and isn't charging.
- **Local geofences:** Named circular zones (`Home`, `Work`, `School`) checked right on the phone with edge hysteresis so arrival and departure events fire cleanly without jitter.
- **Local threshold rules:** Instant alerts on the device when a reading crosses a threshold (like low battery or high speed) with cooldowns so it won't spam you.
- **Quick action buttons:** One tap buttons rendered right on the companion screen (like **Check in** or **Send SOS**) that can attach a fresh GPS and battery snapshot.
- **Offline queue:** If the phone goes through a tunnel or loses reception, events are saved locally and flushed in order the moment connectivity returns.
- **Native push alerts:** Your parent app can push normal or urgent alerts back over P2P, showing up as real Android system notifications even on the lock screen.
- **Optional web app access:** Flip on web UI access and the companion app gets an **Open app** button that opens your parent project's private web interface over an encrypted P2P tunnel without publishing it to the public internet.

## Running multiple companion apps (or alongside Open Fabrica)

Every exported APK gets its own unique Android package ID (`io.openfabrica.companion.p<id>_<slug>`), its own isolated sandbox, its own Ed25519 Node ID, and random loopback ports. That means you can install several different exported companion apps side by side on the same phone, and even run them right alongside the full Open Fabrica Android app, with zero port or file conflicts.

One small tip: if you install the **same** companion app both inside full Open Fabrica and as a standalone APK on the same phone, both will show up as separate paired devices on your PC and report separately. Pause or uninstall one of the two so you aren't polling GPS twice.

## Connectivity & privacy

- **Zero public URL needed:** Companion apps find your parent instance by its cryptographic Ed25519 **Node ID** (`ofn_...`) over mutual TLS 1.3. Unknown devices are rejected during the TLS handshake before any app code runs.
- **Works on Wi-Fi or mobile data:** Local Wi-Fi works automatically over mDNS. Over 4G/5G outside the house, companion apps reuse your host's existing HTTPS/tunnel (`/__of/p2p`) or your own self hosted `openfabrica relay` (all traffic stays end to end encrypted).
- **Clear consent and instant revoke:** Users see every sensor and update interval before installing, can pause or uninstall in one tap on the phone, and you can remove a device from **Paired devices** on the parent machine at any time to cut off access immediately.

[Back to README](./README.md) / [Android](./ANDROID.md) / [Hosting](./HOSTING.md)

# Open Fabrica on Android

[README](./README.md) / [Getting Started](./GETTING_STARTED.md) / [Hardware](./HARDWARE.md)

Open Fabrica runs its full engine straight on any unrooted Android phone or tablet. The web server, SQLite databases, Studio UI, and `cloudflared` all ship inside one APK.

## Installing

Grab the `.apk` from [GitHub Releases](https://github.com/dark-rumlinger/open-fabrica/releases), allow installation if Android asks, and open the app. No root required.

If you've already set up Open Fabrica on a desktop machine, scan the one time Home LAN QR code from the Android Welcome screen to pull your provider config over instead of pecking API keys out on a phone keyboard.

## Where Android shines (and where desktop wins)

Let's be honest: writing long prompts and tweaking wide dashboards is nicer on a real desktop monitor. Where Android shines is everything a phone already carries in your pocket:

- **Spare phone home server:** Turn on **Hub Mode** and **Auto start on boot** on an older Android phone or tablet and you get a silent, low power server with Wi-Fi, a screen, and a battery that doubles as a free mini UPS when the power flickers.
- **Publishing on the go:** Because `cloudflared` is packed right inside the APK, you can expose an app running on your phone to a public URL in one tap with no router setup.
- **Native Share intake:** Send photos, files, or links straight from any other Android app into Open Fabrica through the normal Android Share sheet.
- **Background companion apps & Remote studio:** Scan a pairing QR code under **Settings -> Companion apps** to run native background companion apps from your home PC or Raspberry Pi, or export a standalone ~6 MB Android `.apk` for family members who don't run Open Fabrica ([COMPANION.md](./COMPANION.md)). You can also open your home PC's **Remote studio** from your phone without exposing port 5734.

## Phone hardware bridges

Every bridge starts off and is enabled per project under **Hardware & Devices**:

| On your phone | What you can build |
|---|---|
| Camera & microphone | Local security camera, barcode/QR scanner tools, timelapse capture, audio recording, and spoken announcements. |
| NFC | Tap NFC stickers or RFID cards on the back of the phone for inventory, door check in, or room triggers. |
| GPS / GNSS | Live trip loggers, delivery trackers, and geofence alerts. |
| Bluetooth Low Energy (BLE) | Read nearby BTHome, RuuviTag, Xiaomi, SwitchBot, scale, and CO2 sensors without buying a separate bridge box. |
| Onboard sensors | Battery level, charging state, thermals, Wi-Fi signal, ambient light, barometer, compass, proximity, and motion. |
| Infrared blaster | Control TVs and air conditioners on phones that have an IR emitter. |
| SMS & call log | Send SMS alerts or react to incoming messages and calls through your phone's own SIM card. |
| USB OTG serial & RTL-SDR | Plug in microcontroller boards, OBD-II adapters, serial devices, or an RTL-SDR radio dongle over USB-C/OTG. |

## Android Auto *

The Android app includes a native Android Auto Car App service, so apps you create can appear right on your car screen:

- Show driver safe lists, grids, status panes, and message cards (garage doors, arrival toggles, gate openers, or live vehicle and sensor telemetry).
- Push car toasts and voice read alerts that accept hands free voice replies.
- Opening Open Fabrica in your car wakes the background engine on your phone automatically if it was stopped.

>*Important: Android Auto currently only shows notifications, when Open Fabrica reaches the Play Store you can start building full custom apps. It's a security constraint we can not bypass.

## Always on hub tips

If you leave a spare phone plugged in as a dedicated Open Fabrica server:
1. Enable **Hub Mode** and **Auto start on boot** in the Android control sheet.
2. Exempt Open Fabrica from Android battery optimization when prompted so Android doesn't kill your web server, MQTT broker, or scheduled jobs while the screen is off.

[Back to README](./README.md) / [Hardware](./HARDWARE.md) / [Hosting](./HOSTING.md)

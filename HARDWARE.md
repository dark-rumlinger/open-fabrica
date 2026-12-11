# Hardware, devices & simulators

[README](./README.md) / [Capabilities](./CAPABILITIES.md) / [Android](./ANDROID.md)

Cloud builders live in a browser tab, so they're blind to everything on your desk or local network. Because Open Fabrica runs right on your computer, Raspberry Pi, or Android phone, the apps you build can read sensors, drive printers, control lights, and talk to local equipment directly without bouncing through a third party cloud.

## Locked off by default

All 30 hardware and local network categories start **off**. An app can't touch a camera, printer, serial port, or smart switch unless you turn it on.

You control hardware in two layers inside the Studio:

- **Hardware & Devices (global):** Flip on only the categories you actually care about and register devices in your shared pool. Hit **Scan network** to discover compatible LAN gear (printers, smart home hubs, cameras, TVs, Chromecast and Sonos players) without blocking serial or Bluetooth ports, then hit **Test** to make sure a device responds before building an app around it.
- **Per project overrides:** Decide which apps get access to which categories. Your shop counter app can print receipts and scan NFC badges while a public website hosted on the exact same machine stays completely cut off from local gear.

Open Fabrica also knows what the host OS can actually support. Raspberry Pi GPIO/I2C/SPI only shows up on Linux SBCs, and if a category needs an optional helper tool (like `ffmpeg` for USB or RTSP cameras), the Devices screen tells you plainly and offers a one click install where supported.

---
![Addin a device](add_device.jpg)

## Test everything first with simulators

You don't need real hardware plugged in to build an app. Almost every hardware group includes a virtual simulator:

- Build an OBD-II car gauge panel against simulated speed, RPM, coolant temp, and fault codes before plugging into a real car.
- Lay out thermal receipts, smart home dashboards, energy graphs, EV charger controls, or 3D printer monitors using live simulated readings.
- Run a drone light show through the 3D physics and collision simulator before flying real drones.

When you hook up real gear later, swap the device target in **Hardware & Devices** without rebuilding your app.

## What works out of the box

Hardware categories sit in five sections inside the Studio:

**Home & media**
Home Assistant, Philips Hue, Shelly, WLED, Tasmota, ESPHome, Zigbee2MQTT, Govee, LIFX, and Nanoleaf, plus an embedded MQTT broker and an Apple HomeKit QR bridge. USB, IP, ONVIF, RTSP, and Wi-Fi cameras (GoPro, Canon, Sony) with motion clips and AI scene checks. Local microphones and speakers, plus casting to Chromecast, AirPlay, Sonos, Roku, LG webOS, Samsung Tizen, Android TV, and DLNA. Desk pixel clocks and e-ink screens (AWTRIX 3, Pixoo 64, TRMNL, OpenEPaperLink), DSMR P1 smart energy meters, EV chargers (OCPP 1.6J, Tesla Wall Connector Gen 3, OpenEVSE), and IR blasters.

**Sensors & I/O**
Bluetooth Low Energy (BTHome, RuuviTag, Xiaomi, SwitchBot, scales, CO2 monitors, heart rate and fitness gear), NFC and RFID readers, smartwatches and wearables (Apple Watch, Wear OS, Gadgetbridge, `.FIT`/`.GPX`/`.TCX` workouts), host sensors (battery, thermals, light, barometer, compass, accelerometer), Linux/Raspberry Pi GPIO, I2C, SPI, and 1-Wire, Modbus TCP, and USB / RS-232 / RS-485 serial ports.

**Vehicles & field**
Android Auto car screens, ELM327 OBD-II car diagnostics, raw CAN bus with Vector DBC decoding, GPS/GNSS receivers (native Android, NMEA, `gpsd`), RTL-SDR spectrum, audio, and 433 MHz sensor decoding, and drone swarms (Skybrush, MAVLink, Tello EDU, Crazyflie).

**Desktop & makers**
ESC/POS thermal receipt printers, ZPL / Brother QL / Phomemo / Niimbot label printers, regular network and OS printers, Wi-Fi AirScan/eSCL scanners, 3D printers and CNC mills (Bambu Lab, Elegoo, Klipper/Moonraker, OctoPrint, PrusaLink, GRBL), robotics (LEGO Powered Up, SPIKE Prime, Mindstorms EV3/51515, Pybricks, micro:bit, Arduino/ESP32 Firmata), MIDI 1.0 gear, 30 FPS Art-Net and sACN DMX lighting, OSC, OBS Studio, and opt in desktop macros and USB foot pedals.

**Network & comms**
Home lab tools (Wake-on-LAN, NUT UPS batteries, SNMP, local Docker, allowlisted SSH) and local SIP VoIP desk phones and IP door intercoms.

Running on an unrooted Android phone also bridges the phone's own camera, NFC, GPS, BLE, sensors, IR emitter, SMS, USB OTG serial, and Android Auto directly. See [ANDROID.md](./ANDROID.md).

## Responsible use

>You're responsible for having permission before accessing cameras, microphones, networks, or personal data, and for following local privacy, radio, and safety laws.

[Back to README](./README.md) / [Android](./ANDROID.md) / [Hosting](./HOSTING.md)

# Built in capabilities

[README](./README.md) / [Getting Started](./GETTING_STARTED.md) / [Hardware](./HARDWARE.md)

Open Fabrica packs many capabilities straight into the binary. No plugins to hunt down and no sidecar servers to babysit. Describe what your app needs and Open Fabrica wires the right pieces together.

## Core apps, data & auth

| Capability | What it does |
|---|---|
| App Foundations & PWAs | Multi page web apps that install onto phone and tablet home screens with offline support, SEO tags, and managed external OAuth2/API connections. |
| Pages, Files & Archives | Reusable layouts and components, private uploads with expiring signed links, HTML to PDF rendering, ZIP archives, and phone or USB barcode scanning. |
| APIs & Live Streams | REST endpoints with row level permissions, sandboxed server functions, CSV import/export, and live Server Sent Events (SSE). |
| Database & Search | Isolated per app SQLite database with full text keyword search, semantic vector search, hybrid knowledge bases, and expiring key value storage. |
| Time Series & Alerts | High frequency sensor and metric history with minute to day rollups, percentiles, threshold rules, and silent device alerts. |
| Maps, GPS & Geofencing | Interactive maps with offline tile serving, circle and polygon geofences, radius search, route tracks, and GeoJSON/GPX/KML import and export. |
| External Databases | Connect directly to existing PostgreSQL, MySQL/MariaDB, SQL Server, or Redis/Valkey databases. |
| External Storage | Connect S3 compatible buckets, WebDAV servers, or SFTP storage alongside local files. |
| Accounts & Workspaces | Sign up and login, Google and GitHub OAuth, TOTP two factor auth, magic links, roles, multi tenant workspaces, scoped app API keys, and encrypted secrets. |
| Invisible Bot Shield | Self hosted anti bot protection with no third party CAPTCHA accounts or puzzle popups. |

## Business, commerce & office

| Capability | What it does |
|---|---|
| Payments | Stripe and PayPal one time checkouts, subscriptions, and verified payment webhooks. |
| Bookings | Timezone safe appointment, class, and room scheduling with opening hours, buffers, blackout dates, double booking prevention, group waitlists, self service rescheduling, and `.ics` invites. |
| Tickets & Passes | Cryptographic QR event tickets, vouchers, membership cards, and loyalty stamp/points passes with double scan proof door check in and transfers. |
| Bookkeeping & E-Invoices | Double entry ledger in exact minor units, bank statement import (OFX, QFX, CAMT.053, MT940, CSV) with deduplication, receipt matching, P&L and Balance Sheet reports, and UBL 2.1 e-invoices. |
| Office Files | Parse, import into SQLite, and generate real Excel (`.xlsx`), Word (`.docx`), PowerPoint (`.pptx`), and `.epub` files. |
| PDFs, OCR & E-Signatures | Inspect, fill, merge, split, watermark, and extract text from PDFs, run OCR on scans, and collect multi signer electronic signatures with SHA-256 certificates. |
| Calendar & Contact Sync | CalDAV and CardDAV sync with iCloud, Nextcloud, Fastmail, and similar servers, including free/busy checks. |
| Feeds | Publish subscribable RSS/Atom feeds and live `.ics` calendars straight from project data. |

## Real time, media & comms

| Capability | What it does |
|---|---|
| Multiplayer, Chat & Calls | WebSocket rooms, authoritative 2D/3D game logic, matchmaking, private WebRTC voice and video calls, in game proximity voice, an embedded STUN/TURN relay, and optional end to end encryption. |
| P2P Node Mesh | Pair multiple Open Fabrica instances (desktop, Pi, Android) by Ed25519 NodeID over mutual TLS 1.3 to exchange live events and call private project APIs with no router port forwarding. Works over local Wi-Fi mDNS, your existing HTTPS/tunnel, or a self hosted relay, with a built in offline simulator. |
| Companion Apps & APK Export | Declare native background apps for Android phones and other Open Fabrica devices with GPS, battery and onboard sensors, local geofences, threshold alerts, quick buttons, offline queuing, and native push notifications over encrypted P2P. Run inside Open Fabrica via QR scan or export as a signed standalone Android APK with custom name and icon. |
| Collaborative Editing | Shared docs and whiteboards with live cursors, conflict free offline merging, and named version snapshots. |
| Live Video Broadcasting | Sub second live streaming from a browser camera, screen, or OBS to many viewers, with live viewer counts, lower third and ticker overlays, and saved VOD clips. |
| Photo, Audio, Video & Search | Image resizing, cropping, watermarking, and GPS stripping. FFmpeg video/audio conversion, trimming, thumbnails, and streaming. AI image, video, and speech generation, QR and barcode generation, plus zero key web, 3D model, audio, and stock photo search. |
| Email | Local inbox, direct MX sending with DKIM, SMTP/IMAP relay, SendGrid/Mailgun/Resend API support, named templates, and inbound routing rules. |
| Chat Bots | Interactive bots with commands, buttons, and conversation history on Telegram, Slack, Discord, and WhatsApp. |
| Notifications & Web Push | In app notification feeds and browser push alerts. |
| SMS & Telephony | SMS, voice alerts, and phone verification codes via cloud services, native Android SMS/call logs, or a local USB SIM modem. |
| VoIP & Door Intercoms | Local SIP desk phones and IP door intercoms: register, dial, answer, hang up, DTMF tones, and caller ID events. |
| Webhooks | Verified inbound webhooks (native signature support for Stripe, GitHub, Slack, Discord, and more) with failure logs and replay, plus signed outbound delivery. |

## AI, automations & testing

| Capability | What it does |
|---|---|
| In App AI & Agents | Hosted assistants inside your apps that search project tables and uploaded documents with source citations, plus multi step autonomous agent endpoints. |
| Model Context Protocol (MCP) | Expose app functions, tables, and files over MCP to external AI tools, and let apps call external MCP servers. |
| Schedules & Workflows | Cron/interval schedules, event triggers, and durable multi step pipelines that pause for human approvals, branch, loop, or roll back on error. |
| Browser & Page Monitors | Headless browser screenshots, single page app extraction, external URL PDFs, and scheduled website change alerts. |
| Folder Watchers | Watch local folders and trigger workflows automatically when files are dropped in. |
| Testing & Analytics | Automated desktop and mobile browser verification, API smoke probes, live health checks, and local visitor analytics. |

## Smart home & home lab (opt in)

| Capability | What it does |
|---|---|
| MQTT Broker | Embedded MQTT broker (WebSocket and optional TCP) plus bridges to existing LAN brokers. |
| LAN Utilities | Wake-on-LAN for sleeping PCs or NAS boxes, mDNS/Bonjour discovery, reachability checks, and allowlisted LAN HTTP calls. |
| Smart Home Gear | Local control for Home Assistant, Philips Hue, Shelly, WLED, Tasmota, ESPHome, Zigbee2MQTT, Govee, LIFX, and Nanoleaf. |
| Apple HomeKit Bridge | Expose virtual or real switches, lights, buttons, sensors, locks, and garages natively to iPhone, Apple Watch, and Siri via QR code. |
| Cameras & NVR | USB webcams, LAN IP/ONVIF/RTSP cameras, and Wi-Fi cameras (GoPro, Canon, Sony) with live viewing, motion detection, MP4 clip recording, and AI vision alerts. |
| Local Audio | Microphone capture, noise detection, synthesized chimes and alarms, spoken TTS announcements, and speaker playback. |
| TVs, Speakers & Casting | Cast media or live app pages to Chromecast, AirPlay, Sonos, Android/Google TV, Roku, LG webOS, Samsung Tizen, and DLNA players. |
| Desk Clocks & E-Ink | Push live stats and alerts to AWTRIX 3 / Pixoo 64 pixel clocks and TRMNL / OpenEPaperLink / ESP32 e-paper displays. |
| Energy Meters | Live electricity, solar export, and gas telemetry from DSMR P1 smart meters with tariff tracking and spike alerts. |
| EV Chargers | Local OCPP 1.6J charging station controller plus Tesla Wall Connector Gen 3 and OpenEVSE support with breaker clamps. |
| Home Lab Ops | NUT UPS battery monitoring, SNMP queries, local Docker container management, and allowlisted SSH commands. |
| Infrared Remotes | Store and send IR commands to TVs, air conditioners, and AV gear via native emitters or network IR blasters. |

## Physical gear, vehicles & maker tech (opt in)

| Capability | What it does |
|---|---|
| Printers & Scanners | ESC/POS thermal receipts, ZPL / Brother QL / Phomemo / Niimbot shipping and barcode labels, regular network and OS printers, and Wi-Fi AirScan/eSCL scanners. |
| NFC & RFID | Read and write NFC tags and RFID badges via phone readers, USB PC-SC readers, serial PN532 modules, or LAN bridges. |
| Bluetooth Low Energy | Passive decoding for BTHome, RuuviTag, Xiaomi, SwitchBot, BLE scales, and CO2 monitors, plus heart rate and fitness devices. |
| Wearables | Apple Watch and Wear OS glances and quick actions, Gadgetbridge ingest, and `.FIT`, `.GPX`, and `.TCX` workout parsing. |
| GPS / GNSS | Native Android GPS or USB/TCP NMEA and `gpsd` receivers for live fixes, distance, and track logging. |
| Host Sensors | Battery, charging state, thermals, Wi-Fi RSSI, ambient light, barometer, accelerometer, proximity, and compass. |
| Desktop Control | Opt in clipboard actions, window management, validated media/hotkey macros, allowlisted app launchers, screen capture, and USB foot pedals or macro pads. |
| Android Auto | Driver safe lists, grids, panes, toasts, and voice read alerts with voice replies on Android Auto car screens. |
| OBD-II Diagnostics | Live car gauges, VIN, battery voltage, and Check Engine fault codes over ELM327 USB, Bluetooth, BLE, or Wi-Fi adapters. |
| CAN Bus | Raw CAN bus monitoring and Vector DBC decoding for EV batteries, boats, agricultural gear, and robotics. |
| 3D Printers & CNC | Monitor and control Bambu Lab, Elegoo, Klipper/Moonraker, OctoPrint, PrusaLink, and GRBL machines. |
| Robotics & Maker Boards | Drive LEGO Powered Up/Control+/BOOST, SPIKE Prime, Mindstorms EV3/51515, Pybricks, micro:bit, and Arduino/ESP32 Firmata boards. |
| Raspberry Pi GPIO | Direct Linux/Raspberry Pi GPIO pins, I2C, SPI, and 1-Wire sensors with calibrated drivers. |
| Modbus & Serial | Modbus TCP industrial controllers and cross platform USB / RS-232 / RS-485 serial streaming. |
| MIDI | MIDI 1.0 routing and CC mapping, synth patch libraries, step sequencers, and MIDI beat clock. |
| Stage Lighting & Show | 30 FPS Art-Net and sACN DMX lighting, WLED pixel rigs, bidirectional OSC, and native OBS Studio control. |
| Radio (RTL-SDR) | Live spectrum waterfall, band scanning, FM/AM audio demodulation, and 433/868/915 MHz wireless sensor decoding. |
| Drone Swarms | Drone light show choreography with 3D collision and geofence safety checks, physics simulator, Skybrush `.skyc`, MAVLink, Tello EDU, and Crazyflie. |

## Adding more

Almost every hardware group ships with a virtual simulator so you can test before plugging real gear in (see [HARDWARE.md](./HARDWARE.md)). If you need an external API that isn't listed here, you can also load a JSON Dynamic Capability Pack into a running instance without restarting.

[Back to README](./README.md) / [Hardware](./HARDWARE.md) / [Hosting](./HOSTING.md)

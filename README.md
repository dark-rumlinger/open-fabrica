<a href="https://github.com/dark-rumlinger/open-fabrica/releases"><img src="https://img.shields.io/badge/Releases-Download-111111?style=flat-square&logo=github&logoColor=white" alt="Download Releases" /></a>
<a href="./LICENSE"><img src="https://img.shields.io/badge/License-Freeware%20EULA-2b2b2b?style=flat-square" alt="License: Freeware EULA" /></a>
<img src="https://img.shields.io/badge/Platforms-Windows%20%2F%20macOS%20%2F%20Linux%20%2F%20Pi%20%2F%20Android-1c1c1c?style=flat-square" alt="Supported Platforms" />

[Try it](#try-it) · [Off grid mode](#when-the-internet-goes-down) · [Videos](#featured-videos) · [Documentation](#documentation)

# Open Fabrica

**Build the most advanced sites, apps, APIs and (multiplayer) games without any technical knowledge required, all served live on your own machine. It keeps working during total internet blackouts and disaster scenarios.**

Open Fabrica is a self contained AI platform that runs on Windows, macOS, Linux, Raspberry Pi, and Android with zero setup.

1. **Builds complete projects autonomously** from plain language, complete with databases, logins, realtime features, offline voice, and automated browser testing.
2. **Hosts and shares anywhere**, from private local use and home Wi-Fi to the public internet or direct peer to peer.
3. **Connects directly to your hardware**, including cameras, printers, TVs, smart homes, cars, drones, and IoT sensors.
4. **Keeps running during a total internet blackout** with local AI, offline voices, and complete off-internet networks over Wi-Fi hotspots, Wi-Fi HaLow, and peer to peer mesh.

Start with a simple idea. Before long you will be building things you did not think were possible on a single device.

## Try it

1. Grab the latest release from [Releases](https://github.com/dark-rumlinger/open-fabrica/releases).
2. Double-click it on Windows, run `./openfabrica` on macOS or Linux, or install the APK on Android.
3. Follow the quick setup and start building right after!

New here? Watch the [overview video](https://youtu.be/WiBrVpQOVGk), follow the [setup guide](./guides/setup-open-fabrica/setup-open-fabrica.md), or jump straight to [all videos](#featured-videos) and [documentation](#documentation).

## How it fits together

Everything in Open Fabrica lives inside one file and works together as a single connected system. The builder does not just generate pages; every project it creates can natively combine databases, logins, realtime features, AI, offline voice, physical hardware, MCP tools, and off-grid networks out of the box.

**Build and intelligence**
- **Builder:** Describe what you want in plain language. The builder plans it, creates the full project (interface, database, accounts, APIs, realtime updates, background jobs, payments, email, or AI agents), tests it in a real browser, and fixes its own bugs.
- **AI providers and offline voice:** Connect cloud AI providers or run free local AI models on your own computer. Optional add-ons installed right inside Open Fabrica add natural offline neural voices, voice cloning from an MP3, WAV, or microphone, offline speech recognition, media processing, and browser checks. Both the builder and every project you create share them automatically.
- **Multilingual support:** Open Fabrica speaks 12 languages (including right to left support) and replies in your language. Every project you create also has native multilingual support built in, so visitors can switch languages seamlessly without third party translation tools.

**Host and survive off-grid**
- **Hosting and sharing:** Every project is ready to use the moment it is built. Run it privately on your device, share it on home Wi-Fi, publish it to the internet with a tunnel or your own domain and HTTPS, or connect peer to peer with no central server.
- **Off-grid and emergency networks:** Built to keep operating during internet blackouts and disasters. Because libraries, databases, local AI, and offline voices stay on your device, your projects keep working with zero internet, and Open Fabrica can create complete off-internet networks using Wi-Fi hotspots, Wi-Fi HaLow, peer to peer mesh sync, offline maps, cellular modems, and radio reception.
- **Nodes and companions:** Link multiple PCs, Raspberry Pis, and phones into one encrypted peer to peer mesh. Your projects can share data across devices, borrow hardware from another machine, or send lightweight companion helpers to phones and desktops for GPS, geofences, sensors, and push alerts.

**Connect to the real world**
- **Hardware, devices, and MQTT:** Give your projects opt in access to real gear (scanned automatically): cameras, TVs, speakers, receipt and label printers, smart home lights and plugs, Apple HomeKit, Bluetooth sensors, cars and Android Auto, 3D printers, robots, drones, NFC tags, MIDI gear, stage lighting, and radios. Every project also includes its own built in MQTT broker so smart sensors, ESP32 boards, and IoT devices can stream live readings straight into your project, save history, and trigger automations with no separate server needed.
- **Two way MCP connectivity:** Works in both directions. Every project gets its own MCP address (protected by API keys) so external AI tools and assistants can read its data, access files, and run its functions. Open Fabrica can also connect out to other MCP servers (such as Blender or external services) so both the builder and your projects can control them directly.
- **Remote control, packs, and bots:** Manage Open Fabrica and build projects remotely from your phone, another computer, or Telegram chat. Extend the whole platform with drop in custom packs and connect messaging bots (Telegram, Slack, Discord, WhatsApp) directly to your projects.

**Safe and portable**
- **Snapshots, exports, and backups:** Test changes safely with staging and version snapshots, share or move any project as a single file, protect logins with two factor authentication, and keep encrypted backups of your entire setup.

## When the internet goes down

Open Fabrica is built to stay useful from a single offline device all the way up to a neighborhood (and beyond) emergency network:

1. **You alone (zero internet, no extra gear)**
   The internet and mobile data go down. Your projects still open and run normally on your laptop, Raspberry Pi, or phone because their files, databases, offline maps, local AI, and offline voices all live on your device. You can even keep building new projects with local AI.
2. **One room, home, or shelter (no router needed)**
   Turn on the built in Wi-Fi hotspot on a laptop, Raspberry Pi, or phone. People nearby join the Wi-Fi or scan a QR code and land straight on your welcome page: a check in board, local group chat, voice and video calls, or a shared offline map. Visitors need no internet connection and no store downloads.
3. **A street or neighborhood (up to a few kilometers)**
   Connect a battery powered Wi-Fi HaLow bridge or pair multiple PCs, Raspberry Pis, and phones via QR code into an encrypted peer to peer mesh. Neighbors can run shared supply boards, collaborative notes, local live broadcasts, and tamper evident handoff records with no central server.
4. **Beyond your neighborhood (city and regional)**
   When mobile internet collapses or jams, basic SMS often still gets through. Open Fabrica can send and receive two way SMS alerts through an Android phone SIM or a USB cellular modem, and receive local FM and AM emergency radio broadcasts with a cheap USB radio dongle.

*Note: long range LoRa radio messaging is not enabled in this release yet and is planned for a future update.*


## Featured videos

Our apologies for the bad AI narration, we will update them soon, but this is an emergency release due to current events on the world stage.

Step by step walkthroughs covering setup, building, sharing, and integrations:

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/WiBrVpQOVGk"><img src="./guides/thumbs/open-fabrica-overview.jpg" width="400" alt="Welcome to Open Fabrica" /></a>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/t4dl_mHUFWo"><img src="./guides/thumbs/setup-open-fabrica.jpg" width="400" alt="How to set up Open Fabrica" /></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/r54bVNEeoq8"><img src="./guides/thumbs/add-ai-provider.jpg" width="400" alt="How to add an AI provider" /></a>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/Ktd1BdNOnB8"><img src="./guides/thumbs/connect-local-ai.jpg" width="400" alt="How to run free local AI with Ollama" /></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/NrVYqpYH5AI"><img src="./guides/thumbs/create-first-project.jpg" width="400" alt="How to create your first project" /></a>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/l93bXbOA0MA"><img src="./guides/thumbs/explore-project-tabs.jpg" width="400" alt="Understanding project tabs in Open Fabrica" /></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/q1f-wNpK-mI"><img src="./guides/thumbs/share-on-local-network.jpg" width="400" alt="How to share a project on your home Wi-Fi or hotspot" /></a>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/oOEuEkwcAqc"><img src="./guides/thumbs/publish-to-internet.jpg" width="400" alt="How to publish a project to the internet" /></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/Xg5aLtvZ-a0"><img src="./guides/thumbs/export-project-releases.jpg" width="400" alt="How to use snapshots, staging, and project exports" /></a>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/Rl6tMWlKSwk"><img src="./guides/thumbs/backup-and-transfer.jpg" width="400" alt="How to back up and transfer Open Fabrica" /></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/6uYgMzZHb1s"><img src="./guides/thumbs/connect-mcp-servers.jpg" width="400" alt="How to connect to MCP servers (Blender example)" /></a>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/sdLOknTSS1k"><img src="./guides/thumbs/setup-remote-studio.jpg" width="400" alt="How to set up Remote Studio" /></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/qYK02r1W8m0"><img src="./guides/thumbs/connect-telegram.jpg" width="400" alt="How to connect Telegram to Open Fabrica" /></a>
    </td>
    <td align="center" width="50%">
      <a href="https://youtu.be/tuWBz1N4Sd0"><img src="./guides/thumbs/users-and-2fa.jpg" width="400" alt="How to manage users and enable two-factor authentication" /></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="https://youtu.be/maYokMqNI8c"><img src="./guides/thumbs/use-mqtt.jpg" width="400" alt="How to use MQTT in Open Fabrica" /></a>
    </td>
    <td align="center" width="50%"></td>
  </tr>
</table>

For the full list of videos check [youtube.com/@open_fabrica](https://www.youtube.com/@open_fabrica)


## Documentation

**Getting started**
- [Welcome to Open Fabrica](./guides/open-fabrica-overview/open-fabrica-overview.md) ([PDF](./guides/open-fabrica-overview/open-fabrica-overview.pdf))
- [How to set up Open Fabrica](./guides/setup-open-fabrica/setup-open-fabrica.md) ([PDF](./guides/setup-open-fabrica/setup-open-fabrica.pdf))
- [How to add an AI provider](./guides/add-ai-provider/add-ai-provider.md) ([PDF](./guides/add-ai-provider/add-ai-provider.pdf))
- [How to run free local AI with Ollama](./guides/connect-local-ai/connect-local-ai.md) ([PDF](./guides/connect-local-ai/connect-local-ai.pdf))
- [How to create your first project](./guides/create-first-project/create-first-project.md) ([PDF](./guides/create-first-project/create-first-project.pdf))
- [Understanding project tabs in Open Fabrica](./guides/explore-project-tabs/explore-project-tabs.md) ([PDF](./guides/explore-project-tabs/explore-project-tabs.pdf))

**Sharing, releases, and backups**
- [How to share a project on your home Wi-Fi or hotspot](./guides/share-on-local-network/share-on-local-network.md) ([PDF](./guides/share-on-local-network/share-on-local-network.pdf))
- [How to publish a project to the internet](./guides/publish-to-internet/publish-to-internet.md) ([PDF](./guides/publish-to-internet/publish-to-internet.pdf))
- [How to use snapshots, staging, and project exports](./guides/export-project-releases/export-project-releases.md) ([PDF](./guides/export-project-releases/export-project-releases.pdf))
- [How to back up and transfer Open Fabrica](./guides/backup-and-transfer/backup-and-transfer.md) ([PDF](./guides/backup-and-transfer/backup-and-transfer.pdf))

**Integrations, hardware, and security**
- [How to connect to MCP servers (Blender example)](./guides/connect-mcp-servers/connect-mcp-servers.md) ([PDF](./guides/connect-mcp-servers/connect-mcp-servers.pdf))
- [How to set up Remote Studio](./guides/setup-remote-studio/setup-remote-studio.md) ([PDF](./guides/setup-remote-studio/setup-remote-studio.pdf))
- [How to connect Telegram to Open Fabrica](./guides/connect-telegram/connect-telegram.md) ([PDF](./guides/connect-telegram/connect-telegram.pdf))
- [How to manage users and enable two-factor authentication](./guides/users-and-2fa/users-and-2fa.md) ([PDF](./guides/users-and-2fa/users-and-2fa.pdf))
- [How to use MQTT in Open Fabrica](./guides/use-mqtt/use-mqtt.md) ([PDF](./guides/use-mqtt/use-mqtt.pdf))

*Early January the full advanced documentation will be available together with security guides*

## Why now?
The public preview release was scheduled for early 2027. However, with tensions rising on the global stage and an ever-increasing wave of hacking attempts by AI swarms, we think now is the right time, even though this is a community preview and definitely not the first official release, it's good enough.

## Why not open source (yet)?

Open Fabrica has a lot of power under the hood, and we'd rather keep the guardrails bolted shut than hand out a toolkit for abuse, because it can wreak real havoc and quickly attract bad actors. 

Every release ships with `SHA256SUMS` checksums so you can verify what you're running, and we actively encourage you to monitor its traffic with your own firewall.

We understand that you may want to wait for binaries officially signed for Windows, macOS and Android. But for the ones who want to try it, it's here.

*Note: This decision is not final and depends on community response and also talks with regulators, so we might release the source at a later stage, e.g. at the 1.0.0 milestone.*

## Hackers are invited

Found a security bug? Reach out via [dark_rumlinger@protonmail.com](mailto:dark_rumlinger@protonmail.com) until we sorted the official way on this platform.

## About

Built by Dark Rumlinger / [@open_fabrica](https://x.com/open_fabrica)

Enterprise or OEM builds: [dark_rumlinger@protonmail.com](mailto:dark_rumlinger@protonmail.com)
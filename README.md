# Open Fabrica (public preview)

<a href="https://github.com/dark-rumlinger/open-fabrica/releases"><img src="https://img.shields.io/badge/Releases-Download-111111?style=flat-square&logo=github&logoColor=white" alt="Download Releases" /></a>
<a href="./LICENSE"><img src="https://img.shields.io/badge/License-Freeware%20EULA-2b2b2b?style=flat-square" alt="License: Freeware EULA" /></a>
<img src="https://img.shields.io/badge/Platforms-Windows%20·%20macOS%20·%20Linux%20·%20Pi%20·%20Android-1c1c1c?style=flat-square" alt="Supported Platforms" />


> This is a public preview build. Some capabilities aren't finished or fully battle tested yet, and the 1.0.0 release may ship with a different set. We also can't guarantee that existing projects will import cleanly into 1.0.0 or that current backups will restore without issues. We're 99.9% sure they will though, we just need more real world testing. Also note that the self destruct feature isn't guaranteed and may be removed.

Most (AI) app builders hand you a folder of generated code and wish you good luck. You still end up paying for hosting, wiring up a database, fighting auth, chasing webhooks, and renting someone else's cloud just to keep a small project alive.

Open Fabrica skips all of that. The builder, web server, databases, auth, background jobs, and hosting all live inside one single file on your own machine. No Docker, no npm crap, and no monthly platform tax.

Download it, plug in your own key (or run Ollama / llama.cpp offline for free), tell her what you want and let her build. The whole interface, Android app, and builder work natively in many languages, including full right to left Arabic layouts. When it's done writing an app, it opens a real browser on desktop and phone sizes, clicks through the UI, catches what broke, and fixes it before handing it over.

---
![Build end](project_live.jpg)

## Real hardware, not just browser toys

Cloud builders are stuck in a browser tab. They can't touch anything sitting on your desk, in your house, or in your car.

Because Open Fabrica runs locally on Windows, macOS, Linux, Raspberry Pi, or an unrooted Android phone, your apps aren't trapped in a sandbox. You can build real software that talks straight to your own gear:

- A counter app for a small shop that takes bookings, sends calendar invites, and prints receipts straight to a thermal printer on your desk.
- A home hub running on an old Android phone that reads your smart energy meter, watches your local cameras, and shows up in Apple HomeKit via QR code.
- An Android Auto screen for your car with live OBD-II gauges, garage door toggles, and alerts that read themselves aloud while you drive.
- A private team workspace with collaborative docs, encrypted video calls, and automated PDF invoices, hosted on your own domain with automatic HTTPS.
- A workshop tool that tracks your 3D printer, scans NFC tags on parts bins, or drives LEGO robotics and DMX stage lights.

Hardware access is off by default and locked down per project. Almost every hardware group also ships with a virtual simulator, so you can build and test before plugging real gear in. For the full catalog of all capabilities, see [CAPABILITIES.md](./CAPABILITIES.md) and [HARDWARE.md](./HARDWARE.md).

---
![New project view](hardware_categories.jpg)

## Running it

1. Grab the release for your system from [GitHub Releases](https://github.com/dark-rumlinger/open-fabrica/releases).
2. Double click it on Windows, run `./openfabrica` on macOS or Linux, or install the APK on Android.
3. Follow the quick setup, pick a cloud AI key or a local Ollama / llama.cpp model, and describe your first app.

You can also pair Telegram with a QR code and kick off builds from your phone. Full setup notes are in [GETTING_STARTED.md](./GETTING_STARTED.md), and Android specifics (spare phone Hub Mode, phone sensors, and Android Auto) are in [ANDROID.md](./ANDROID.md).

---
![New project view](new_project.jpg)

## Keep it private or put it online

Every app starts private on your own machine. When you're ready to share it, open it on home or office Wi-Fi, publish it online in one click through a tunnel (zero router port forwarding), or attach your own domain with automatic Let's Encrypt HTTPS. You can also link multiple Open Fabrica devices (desktop, Raspberry Pi, Android) privately over **P2P node mesh**, run or export standalone Android **Companion apps** for background GPS, geofences, and alerts ([COMPANION.md](./COMPANION.md)), or manage your home Studio remotely with **Remote studio** and `openfabrica remote` without ever exposing port 5734.

Updating a live app doesn't have to be stressful either. Clone it to a staging copy, test your edits, push the new code live without touching user data, and roll back in one click if something feels off. Details in [HOSTING.md](./HOSTING.md).



## Freeware, zero tracking & why no source

Open Fabrica is free for personal and commercial use under our [EULA](./LICENSE). There's no account to create, no telemetry, and no hidden cloud. Everything sits in one `data/` folder right beside the binary, and **you own 100% of what you build** (the small browser helpers included in generated apps are [MIT licensed](./LICENSE-CLIENT-HELPERS), and third party libraries keep their original terms in [THIRD_PARTY_LICENSES](./THIRD_PARTY_LICENSES)).



We keep the core source closed on purpose. Earlier stripped builds with source attached quickly drew people trying to rip out the safety checks around hardware protocols and hosting. Open Fabrica has a lot of power under the hood, and we'd rather keep the guardrails bolted shut than hand out a toolkit for abuse. Every release ships with `SHA256SUMS` checksums so you can verify what you're running, and we actively encourage watching its traffic with your own firewall.

>Yes, we're aware that some random X guy will say "BREAKING: 'I' rewrote Open Fabrica in Rust and it's 1KB now and open source and running on the dark web." That's their problem, and we hope the authorities keep an eye on that.

Found a security bug? Report it privately via GitHub Security Advisories or check [SECURITY.md](./SECURITY.md). Common questions are answered in [FAQ.md](./FAQ.md).

---

*Built by **Dark Rumlinger** · [@open_fabrica](https://x.com/open_fabrica) · Enterprise, OEM, or custom government builds: [dark_rumlinger@protonmail.com](mailto:dark_rumlinger@protonmail.com)*

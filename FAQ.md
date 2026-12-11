# FAQ

[README](./README.md) / [Getting Started](./GETTING_STARTED.md) / [Security](./SECURITY.md)

### Is Open Fabrica really free? What's the catch?
No catch. Open Fabrica is freeware under our [EULA](./LICENSE) for personal, educational, internal business, and commercial use. No subscriptions, no cut of your apps, no ads, and zero telemetry. If you plug in a cloud AI key, you pay that provider directly for what you use. If you run Ollama or llama.cpp locally, it costs nothing.

### Why is the source closed if releases are on GitHub?
We put out stripped builds with source attached early on and saw people trying to rip the guardrails out to repurpose the hardware and hosting layers for things we explicitly don't want. Open Fabrica packs a lot of local network, protocol, and hardware capability, so we keep the core binary closed to keep those safety checks bolted shut. Official builds and `SHA256SUMS` checksums are posted openly on [GitHub Releases](https://github.com/dark-rumlinger/open-fabrica/releases), and you can still add custom external APIs live through JSON Dynamic Capability Packs and MCP.

### Who owns the apps and data I create?
You do, 100%. Every page, server function, database, and file belongs to you with zero royalties. The small browser helper files included in generated apps are MIT licensed under [LICENSE-CLIENT-HELPERS](./LICENSE-CLIENT-HELPERS), so you can export, host, or hand off what you build freely.

### How is this different from Lovable, Bolt, v0, Replit, or coding editors?
Those tools hand you generated code and leave you to wrangle hosting, databases, logins, email, background jobs, and separate monthly cloud bills. Cloud builders are also stuck in a browser tab and can't touch local gear. Open Fabrica is the whole stack in one file on your own machine: it builds the app, tests and repairs it in a real browser, hosts it locally or online, and talks directly to opt-in hardware and LAN bridges.

### Can I run it 100% offline?
Yes. The Studio UI lives inside the binary and nothing phones home. Pair it with Ollama or llama.cpp on your computer or home network and you don't need an internet connection at all.

### What hardware do I need? Do I need a big GPU?
Open Fabrica itself is light and runs fine on regular Windows, macOS, and Linux laptops, a Raspberry Pi, or an unrooted Android phone. You only need a stronger GPU or extra RAM if you want to run large local AI models on that same device. Small local models (like 7B coding models) handle simpler apps well, while bigger projects turn out much better with a strong cloud model or a larger local model running on another PC on your Wi-Fi.

### Do I need Docker, Node.js, Python, or a database installed?
No. Everything needed to build and host apps ships inside the single binary. If you turn on a specialized optional feature later (like RTSP/USB cameras needing `ffmpeg` or one click tunnels using `cloudflared`), Open Fabrica spots it and helps install it. On Android, `cloudflared` is already bundled inside the APK.

### Can I test hardware apps before plugging in real gear?
Yes. Almost every hardware group ships with a virtual simulator so you can build and test dashboards for smart homes, OBD-II cars, thermal printers, 3D printers, EV chargers, or drones first. See [HARDWARE.md](./HARDWARE.md).

### Can one machine host multiple apps, and can I update live apps safely?
Yes. One instance routes by domain or hostname, so a single computer or Pi can host lots of apps side by side. Clone any live app into a Staging copy to test edits safely, push updates without touching production user data, and roll back to an earlier code snapshot in one click. See [HOSTING.md](./HOSTING.md).

### Can I link multiple Open Fabrica devices together, run background phone companions, or manage my home Studio remotely?
Yes. Every instance has a cryptographic Ed25519 Node ID (`ofn_...`). Under **Settings -> Node mesh** in a project, you can pair a desktop, Raspberry Pi, or Android phone by QR code so apps exchange encrypted events or call private project APIs with no router port forwarding (LAN by default, over your existing HTTPS/tunnel, or via a self hosted `openfabrica relay`). Under **Settings -> Companion**, projects can also create background **Companion apps** (GPS, local geofences, battery/sensors, quick buttons, offline queue, and native Android push alerts) that either run inside Open Fabrica Android via QR scan or export as standalone signed Android APKs ([COMPANION.md](./COMPANION.md)). For remote management, turn on **Remote studio** under global Settings and connect by QR or `openfabrica remote "<invite>"` without ever exposing port 5734. See [HOSTING.md](./HOSTING.md).

### How do I update Open Fabrica or move it to another computer?
Everything lives in one `data/` folder right beside the binary. To update, stop Open Fabrica, drop in the new release binary, and start it again. To move machines, copy the binary and `data/` folder, or use scheduled backups and `.of` project exports. Adding a second device (like a phone or Pi)? Scan the one time QR code during setup to pull your provider config straight across.

### Why do Windows SmartScreen or macOS Gatekeeper pop up warnings?
Preview builds are self signed right now. Official OS code signing and Google Play distribution are planned for milestone 1.0. In the meantime, check any download against the release's `SHA256SUMS` file using the commands in [SECURITY.md](./SECURITY.md).

### Where do I report a security bug or ask about enterprise or government builds?
- Security bugs: Report privately through GitHub's **Security → Report a vulnerability** tab, or email [dark_rumlinger@protonmail.com](mailto:dark_rumlinger@protonmail.com) (see [SECURITY.md](./SECURITY.md)).
- Enterprise, OEM, and custom government builds: Email **Dark Rumlinger** at [dark_rumlinger@protonmail.com](mailto:dark_rumlinger@protonmail.com).
- Updates: [@open_fabrica](https://x.com/open_fabrica) on X.

[Back to README](./README.md) / [Getting Started](./GETTING_STARTED.md) / [Android](./ANDROID.md)

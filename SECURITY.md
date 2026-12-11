# Security & privacy

[README](./README.md) / [Hosting](./HOSTING.md) / [Hardware](./HARDWARE.md)

Open Fabrica runs locally and can touch both the public internet and physical gear, so it keeps hard walls between the Studio, individual apps, and local devices.

## Locked down by default

- **Loopback only Studio:** The admin panel listens strictly on `127.0.0.1:5734` unless you explicitly expose it. Opt in **Remote studio** lets approved devices reach Studio over mutual TLS 1.3 without opening port 5734: it starts off by default, requires password re-auth to pair a device, still enforces your normal admin login, and cuts off live sessions immediately if revoked.
- **Default deny P2P & companion apps:** Unknown Node IDs are dropped during the mutual TLS 1.3 handshake before any app code runs, project peers stay isolated to their own project, companion apps show an explicit sensor/permission preview before installing and can be paused or removed in one tap, and no remote relay is used unless you explicitly add one (any relay only forwards opaque ciphertext).
- **Encrypted secrets:** Provider keys and project secrets are encrypted at rest with AES-256-GCM and scrubbed automatically from AI logs and shareable `.of` exports.
- **Per app isolation:** Each project gets its own SQLite database file, runs custom server functions inside a sandbox with strict timeouts and resource caps, and blocks unsafe private network SSRF requests by default.
- **Hardware off by default:** All 30 hardware and local network categories start disabled and need explicit global and per project approval.
- **Public edge protections:** Published apps get automatic Let's Encrypt HTTPS, per IP rate limiting, brute force account lockout, private file ACLs with expiring signed URLs, Content Security Policy headers, and self hosted invisible anti bot protection.

## Outbound traffic (zero phone home)

We collect zero telemetry, run zero ads, and never phone home to any private server. You can run Open Fabrica completely offline with Ollama or llama.cpp.

It only talks to the internet when you tell it to:
1. Calling a cloud AI provider you configured.
2. Running a zero key web or asset search during a build (stock photos, 3D models, libraries, or web fonts).
3. Downloading an optional helper binary you asked for (like `cloudflared` or `ffmpeg`).
4. Checking GitHub Releases directly for a newer version.
5. Running features inside one of your own apps (webhooks, email, RSS feeds, tunnels, Let's Encrypt renewals, or an opt in P2P relay you configured).

Don't just take our word for it: watch Open Fabrica's traffic with your own firewall or packet sniffer.

## Verifying downloads

Every release on [GitHub Releases](https://github.com/dark-rumlinger/open-fabrica/releases) includes a `SHA256SUMS` file so you can check the binary before running it.

Windows (PowerShell):
```powershell
Get-FileHash .\openfabrica_*.exe -Algorithm SHA256
```

macOS and Linux:
```bash
shasum -a 256 openfabrica_*
# or on Linux:
sha256sum -c --ignore-missing SHA256SUMS
```

## Reporting a vulnerability

Security researchers are welcome to hammer on the binary and its attack surface. Please report anything you find privately so we can patch it before going public:

1. **GitHub Security Advisories (preferred):** Open the repo's **Security** tab and click **Report a vulnerability**.
2. **Email:** Send it to [dark_rumlinger@protonmail.com](mailto:dark_rumlinger@protonmail.com).

Include the Open Fabrica version and OS, what the issue is and its impact, reproduction steps (or a PoC), and any suggested fix if you have one.

[Back to README](./README.md) / [FAQ](./FAQ.md)

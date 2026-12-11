# Hosting & safe updates

[README](./README.md) / [Getting Started](./GETTING_STARTED.md) / [Security](./SECURITY.md)

Open Fabrica has its own web server and TLS engine baked in, so you don't have to export code to a cloud host or wrestle with nginx configs. Every app can stay private on your machine, open up on Wi-Fi, go online through a tunnel, or run on your own domain.

---
![Sharing options](sharing.jpg)

## Four ways to serve an app

### Private on your machine (default)
Every new project stays local. Nothing touches your Wi-Fi or the internet until you say so.

### Home or office Wi-Fi
Flip on LAN sharing to open an app from phones, tablets, or laptops on the same Wi-Fi. Great for family planners, shop boards, and local multiplayer games. If an app needs HTTPS in the browser (cameras, microphones, voice calls, or end to end encryption), Open Fabrica can issue local LAN certificates so those features still work over Wi-Fi.

### One click web tunnels (no router config)
If your ISP sticks you behind CGNAT, or you'd rather not poke holes in your router firewall, use a tunnel instead:
- **Cloudflare Tunnel (`cloudflared`):** Spin up a quick temporary link or bind a permanent public hostname in one click. On Android, `cloudflared` ships right inside the APK.
- **Tailscale:** Reach your apps privately across your own devices or team without opening them to the public internet.

### Custom domain with automatic HTTPS
Point a domain at your computer, Raspberry Pi, or VPS and Open Fabrica handles Let's Encrypt certificates and renewals automatically. Hosting from home on a changing IP? Turn on **Auto-DDNS** so your DNS record tracks your router IP on its own. Reachability and firewall checks help verify ports 80 and 443 before going live.

One Open Fabrica instance routes by hostname, so a single mini PC, desktop, or Pi can host as many separate apps as it can comfortably carry.

---
![Sharing options](host_locally.jpg)

## Linking devices & Remote Studio (P2P)

Sometimes you don't want an app on the public web at all, or you want two Open Fabrica machines (a home desktop, a Raspberry Pi in the garage, and your Android phone) talking privately without messing with router port forwarding.

### P2P node mesh
Every Open Fabrica instance gets its own cryptographic Ed25519 **Node ID** (`ofn_...`). Under **Settings > Node mesh** in any project, you can generate a signed QR invite, scan it on another Open Fabrica device with your camera, and let your apps exchange live events or call each other's private APIs over mutual TLS 1.3.

- **Local Wi-Fi (default):** Nodes find each other over mDNS with zero external servers.
- **Over the internet:** If your host already has HTTPS or a tunnel, paired nodes reuse `/__of/p2p` automatically. If both sides sit behind strict 4G/5G CGNAT with no open ports, you can run your own tiny stateless switchboard with `openfabrica relay --listen :8443` on any cheap VPS (traffic stays end to end encrypted, so the relay never sees plaintext).

### Native background companion apps
Web apps pause when a phone screen locks, which isn't great for family location circles, check in buttons, or battery/sensor trackers. Under **Settings > Companion** in a project (or just ask the assistant to build one), a project can declare a native companion app with collectors (GPS, battery, Wi-Fi, onboard sensors), local geofences, threshold rules, and quick buttons.

You can either scan a **Pairing QR** inside Open Fabrica Android (**Settings > Companion apps**) or click **Export APK** to download a small, signed standalone Android `.apk` with custom app name, icon color, and built in pairing for phones that don't run Open Fabrica. See [COMPANION.md](./COMPANION.md) for the full guide.

### Opt in remote studio
The Studio admin panel stays locked to `127.0.0.1:5734` on your machine. If you want to manage your home PC or headless Pi from your laptop or phone without exposing port 5734:

1. Turn on **Remote studio** under global **Settings** and create a one time 10 minute pairing QR/CLI invite (requires confirming your admin password).
2. On your laptop, run `openfabrica remote "<invite>"` (no local server or database needed, it just opens a local loopback tunnel in your browser), or scan the QR under **Connect to another studio** on another Open Fabrica device.
3. You still sign in with your normal Studio username and password, and clicking **Revoke** kicks a device off immediately.


## Updating live apps without breaking them

Once real people rely on an app, editing it straight in production is asking for trouble. You have two safety nets:

- **Staging copies:** Clone a live project into a Staging copy, tweak and test freely, and promote the new code back to production without touching live user data in the database.
- **Snapshots and one click rollback:** Releases save code snapshots so you can jump back to a working version in one click while keeping your production database intact.

Published apps can also install straight onto iOS and Android home screens as offline PWAs.

---
![Sharing options](snapshots_staging.jpg)

## Backups and moving machines

- Export any project as a single `.of` file (optionally encrypted, with secrets automatically scrubbed when sharing) and import it on another Open Fabrica machine.
- Run manual backups or schedule automatic daily or weekly backups with retention limits and encrypted off site storage.
- To move an entire installation, stop Open Fabrica and copy the binary plus its `data/` folder to the new computer.

For Studio loopback isolation, per app databases, and outbound traffic details, see [SECURITY.md](./SECURITY.md).

[Back to README](./README.md) · [Security](./SECURITY.md) · [FAQ](./FAQ.md)

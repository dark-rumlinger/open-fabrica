# How to publish a project to the internet

Learn how to publish any Open Fabrica project online with a 1-click Quick Link or connect your own permanent domain with automatic HTTPS, DDNS, or a Cloudflare Tunnel.

## Prerequisites

- Open Fabrica is installed and you have built at least one project.
- An active internet connection (required for public internet sharing).

## Step-by-step guide

### 1. Open internet sharing under Publish

Open your project and go to **Publish → Sharing**.
Under **Internet**, choose between **Quick Link** (instant temporary public HTTPS) and **Your Domain** (permanent custom domain with automatic HTTPS).

![Step 1: Open internet sharing under Publish](./images/01-open-internet-sharing.png)

### 2. Go live in one click with Quick Link

Use **Quick Link** for fast demos, testing from a phone outside your home network, or sharing a work-in-progress with zero domain or router configuration.
Click **Create link**. Open Fabrica automatically starts a Cloudflare Quick Tunnel and gives you an instant public HTTPS URL and **QR code** you can copy or share right away.

![Step 2: Go live in one click with Quick Link](./images/02-create-quick-link.png)

> **Tip:** Quick Link addresses are temporary and change when you stop sharing or restart Open Fabrica. Use Your Domain for a permanent URL.

### 3. Connect a permanent address with Your Domain

Switch to **Your Domain** when you want a permanent, memorable address (for example, `mysite.com`) for a live website, store, or team project.
Enter your domain name and save. Open Fabrica provisions and renews **automatic HTTPS** certificates for you.

![Step 3: Connect a permanent address with Your Domain](./images/03-your-domain-overview.png)

### 4. Choose direct routing or a Cloudflare Named Tunnel

Inside **Your Domain**, choose the routing method that fits your network:
- **Direct routing:** ideal for standard home routers or cloud servers, with guided port forwarding, automatic Let's Encrypt HTTPS, and built-in **Auto-DDNS** (DuckDNS, Cloudflare DNS, Porkbun, DynDNS2) to track changing home IPs.
- **Cloudflare Named Tunnel:** ideal when your ISP uses CGNAT, double NAT, or when you prefer not to open any ports on your router.

![Step 4: Choose direct routing or a Cloudflare Named Tunnel](./images/04-direct-vs-tunnel-routing.png)

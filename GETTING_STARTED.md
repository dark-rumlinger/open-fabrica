# Getting started

[README](./README.md)

Open Fabrica ships as one file on desktop and Raspberry Pi, and as a normal APK on Android. You don't need Docker, Node, Python, or a database server installed first.

## Download and run

Grab the build for your system from [GitHub Releases](https://github.com/dark-rumlinger/open-fabrica/releases). If you want to verify the file before running it, grab `SHA256SUMS` too (commands are in [SECURITY.md](./SECURITY.md)).

### Windows
Put `windows_amd64` (standard PC) or `windows_arm64` `.exe` in its own folder, like `C:\OpenFabrica`, and double click it. Preview builds are self signed right now, so Windows SmartScreen will usually warn you the first time. Click **More info**, then **Run anyway**.

It creates a `data/` folder right next to the `.exe` and opens the Studio at `http://127.0.0.1:5734`.

### macOS
Drop `darwin_arm64` (Apple Silicon) or `darwin_amd64` (Intel) into its own folder and run it from Terminal:

```bash
chmod +x openfabrica_*
./openfabrica_*
```

If Gatekeeper complains on the first launch, allow it under **System Settings → Privacy & Security** and run it again.

### Linux and Raspberry Pi
Pick `linux_amd64`, `linux_arm64` (64 bit Raspberry Pi 3/4/5), or `linux_armv7` (32 bit Pi):

```bash
chmod +x openfabrica_*
./openfabrica_*
```

On a desktop machine, open `http://127.0.0.1:5734`. On a headless Pi or home server where you're opening the Studio from another computer, copy the one time setup token printed in the console when it boots. Once set up, you can also enable **Remote Studio (P2P)** in Settings and connect from your laptop with `openfabrica remote` while keeping port 5734 strictly local.

### Android
Install the `.apk` on any Android phone or tablet (no root needed) and open **Open Fabrica**. The whole server runs right on the device. See [ANDROID.md](./ANDROID.md) for Hub Mode, phone bridges, and Android Auto.

## One minute setup

First launch opens a short setup flow:

1. Pick your language. Open Fabrica is genuinely multilingual across the Studio, Android app, Telegram bot, and AI assistant, supporting many languages out of the box: English, Arabic (with full right to left layout), Chinese, Dutch, French, German, Hindi, Japanese, Portuguese, Russian, Spanish, and Ukrainian. You can prompt, chat, and build apps in your own language.
2. Start fresh, or copy an existing setup from another Open Fabrica machine by scanning a Home LAN QR code (or pasting an encrypted offline bundle). Super handy when setting up a phone or Pi so you don't have to retype API keys.
3. Create a local Studio username and password. That login only lives inside your `data/` folder.
4. Connect an AI provider, or skip it and set one up later under **Providers**.
---

[![One minute setup](getting_started.png)](https://www.youtube.com/watch?v=n17afF0SnDo)

## Picking an AI provider

You aren't locked to any single AI vendor. Setup gives you three paths:

- **Cloud API key (pay as you go):** Anthropic Claude, OpenAI, Google Gemini, OpenRouter, Z.ai (GLM), or any custom OpenAI compatible endpoint. Best option if you want fast builds and strong reasoning without a beefy local GPU.
- **Monthly coding plan:** Z.ai Coding Plan (GLM), Kimi Code, MiniMax Token Plan, or Alibaba Coding Plan (Qwen) for flat monthly billing.
- **Local or network (100% free and offline):** Ollama (`http://localhost:11434/v1`) or llama.cpp (`http://localhost:8080/v1`).

A quick reality check on local models: [Ollama](https://ollama.com/download) with a starter coding model like works nicely for smaller tools and quick experiments. Bigger apps with lots of moving parts behave noticeably better with a larger local model (if you have the RAM or VRAM) or a strong cloud model. If you're running Open Fabrica on a Raspberry Pi or an older laptop, you can also run Ollama on a stronger desktop on your Wi-Fi and point Open Fabrica at its LAN IP.

## Your first build

Start a new project, type what you want in plain language (or try one of the starter ideas), and let it go. If anything is ambiguous, it'll ask a quick question in chat before building.

Once the app is built, Open Fabrica opens it in a real browser on desktop and phone viewports, clicks through controls, and fixes bugs it catches. When it's done, open the app and keep tweaking it just by asking for changes.

## Optional: pair Telegram

Want to kick off builds or answer quick questions from Telegram while away from your desk?

1. Message `@BotFather` on Telegram, run `/newbot`, and copy the bot token.
2. Paste the token under **Settings → Telegram** in Open Fabrica and save.
3. Generate a one time QR code or invite link (valid for 15 minutes), scan it on your phone, and tap **Start**.

## Where your files live

Everything Open Fabrica stores (settings, encrypted keys, projects, databases, and uploads) sits inside `data/` right next to the binary. Moving machines is as simple as stopping Open Fabrica and copying the binary plus `data/`.

[Back to README](./README.md) / [Capabilities](./CAPABILITIES.md) / [Hosting](./HOSTING.md)

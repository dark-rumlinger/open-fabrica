# Welcome to Open Fabrica

A walkthrough of Open Fabrica covering cross-platform local-first architecture, project and global navigation, off-grid sharing, direct local and network hardware discovery, and built-in security.

## Step-by-step guide

### 1. Create projects with cloud or local AI

Everything starts on **New project** (`/new`). Describe your project in plain language, pick a starter prompt, or expand **Advanced settings** to choose a cloud AI provider or a free local server such as **Ollama** or **llama.cpp**.

![Step 1: Create projects with cloud or local AI](./images/01-start-from-composer.png)

### 2. Navigate your project workspace

Use **Select project** in the top-left header to switch between projects. Every project workspace is organized into clear tabs (**Chat**, **Content**, **Data**, **Automate**, **Connect**, and **Publish**), with a one-click **Open** button to preview your live project.

![Step 2: Navigate your project workspace](./images/02-project-navigation.png)

### 3. Keep working off-grid without internet

Open the **Publish** tab to share projects over **Home Wi-Fi**, an offline **Wi-Fi hotspot**, or **Wi-Fi HaLow**. Because Open Fabrica mirrors external libraries locally and supports local AI, your projects keep working even with zero internet access. When online, you can also publish to the internet in one click.

![Step 3: Keep working off-grid without internet](./images/03-offgrid-and-sharing.png)

### 4. Global menu and direct hardware discovery

The top-right global menu gives access to Studio-wide tools: **AI providers**, **MCP servers**, **Devices**, **Remote & apps**, **Messaging**, **Users**, **Backups**, and **Settings**.

In **Devices**, enable hardware categories and click **Scan** to discover local and network hardware (smart-home devices, cameras, audio, printers, and sensors) that your projects can interact with directly.

![Step 4: Global menu and direct hardware discovery](./images/04-explore-hardware-and-scan.png)

### 5. Private and secure by design

Open **Settings** from the global menu to review your privacy and security controls:
- **Local-first storage:** Projects, files, and SQLite databases stay on your own device.
- **Encrypted secrets & backups:** AI provider keys and off-site backups are encrypted at rest.
- **Access control:** Role-based user accounts, TOTP two-factor authentication (**2FA**), and opt-in encrypted peer-to-peer **Remote Studio** with no router port forwarding.

![Step 5: Private and secure by design](./images/05-security-and-privacy.png)

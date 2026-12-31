# How to back up and transfer Open Fabrica

Learn how to download instant workspace backups, schedule automatic daily backups, configure encrypted off-site uploads, and transfer your Open Fabrica setup to a new device.

## Step-by-step guide

### 1. Open Backups and download a full zip

Open **Backups** from the menu. Click **Download backup** in the top right whenever you want an immediate full zip archive containing all of your projects, files, settings, and keys.

![Step 1: Open Backups and download a full zip](./images/01-open-backups.png)

### 2. Run a backup and enable a daily schedule

Under **Scheduled backups**:
1. Click **Back up now** to save a local backup right away.
2. Set **Schedule** to **Daily** (or **Weekly**), adjust the time and retention count if needed, and click **Save**.

![Step 2: Run a backup and enable a daily schedule](./images/02-schedule-and-run-backup.png)

### 3. View the restore command

Each saved backup row includes buttons to **Download**, **Restore**, or **Delete**. Click the **Restore** icon to view and copy the exact CLI restore command (`openfabrica restore <file.zip> --force`).

![Step 3: View the restore command](./images/03-inspect-restore.png)

### 4. Configure encrypted off-site backups

Scroll to **Off-site backups** and enable **Enable off-site uploads** to automatically send encrypted copies to **S3 / R2 / B2 / MinIO**, **WebDAV (Nextcloud / NAS)**, or **SFTP / SSH**. Encryption is enabled by default so your backups stay private before leaving your device.

![Step 4: Configure encrypted off-site backups](./images/04-offsite-backups.png)

### 5. Start a device transfer from Settings

To copy your admin account, AI providers, and preferences to a new machine, open **Settings**, scroll down to **Transfer to a new device**, and click **Start device transfer**.

![Step 5: Start a device transfer from Settings](./images/05-open-device-transfer.png)

### 6. Generate a one-time transfer code

Inside the **Transfer to a new device** dialog:
1. Choose **Home Wi-Fi / LAN (QR)** for a device on the same network, or **Remote VPS / Offline (PIN)** for an encrypted paste bundle across any network.
2. Choose whether to include your configured **AI providers and API keys** and **Preferences**.
3. Confirm your current password and click **Create transfer code**. On the new device, pick your language and choose **Transfer from another device** to scan or paste the code.

![Step 6: Generate a one-time transfer code](./images/06-create-transfer-code.png)

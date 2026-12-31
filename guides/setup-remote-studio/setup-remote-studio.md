# How to set up Remote Studio

Learn how to enable encrypted peer-to-peer Remote Studio in Open Fabrica, generate a one-time pairing QR code, and access your Studio securely from another device with no router setup.

## Step-by-step guide

### 1. Open Remote & apps from the menu

From the main screen, open the global menu in the top right and select **Remote & apps**. **Remote studio** starts **Disabled** by default until you explicitly turn it on.

![Step 1: Open Remote & apps from the menu](./images/01-open-remote-menu.png)

### 2. Enable Remote Studio

Click **Enable** in the **Remote studio** header, enter your current admin password to confirm, and click **Enable**. A green **Enabled** badge confirms Remote Studio is active.

![Step 2: Enable Remote Studio](./images/02-enable-remote-studio.png)

### 3. Create a one-time pairing invite

Click **Pair device**, confirm your admin password, enter a **Device label** (for example, `Work laptop`), and click **Create invite**.

![Step 3: Create a one-time pairing invite](./images/03-create-pairing-invite.png)

### 4. Scan the QR code or copy the invite link

The pairing dialog displays a single-use **QR code**, a **CLI command**, and an **Invite link** valid for 10 minutes. Scan the QR code or click **Copy link** to connect from your other device.

![Step 4: Scan the QR code or copy the invite link](./images/04-scan-or-copy-invite.png)

### 5. Connect from another device or revoke access

On another Open Fabrica instance, open **Remote & apps** and click **Add studio** under **Connect to another studio** to scan the QR code or paste your invite link. You can revoke individual devices or click **Disable** on your host anytime.

![Step 5: Connect from another device or revoke access](./images/05-connect-and-revoke.png)

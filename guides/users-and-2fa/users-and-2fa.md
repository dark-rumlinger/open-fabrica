# How to manage users and enable two-factor authentication

Learn how to add team or family accounts with role and project permissions, enable TOTP two-factor authentication with recovery codes, and require 2FA for all Open Fabrica Studio users.

## Step-by-step guide

### 1. Open Users from the menu

From the main screen, open the global menu in the top right and select **Users**. This page lists every account that can sign in to your Studio. Click **Add user** to create a new account.

![Step 1: Open Users from the menu](./images/01-open-users-menu.png)

### 2. Create a user with role and project access

In the **Add user** dialog:
1. Enter a **Username**, **Display name**, and **Password**.
2. Pick a role: **Admin** (full control), **Editor** (build assigned projects), or **Viewer** (read-only access).
3. Keep **Allow access to all projects** on, or toggle it off to select specific projects, then click **Create user**.

![Step 2: Create a user with role and project access](./images/02-create-user-with-role.png)

### 3. Enable 2FA from your Account menu

Open the top-right global menu and select **Account**, then click **Enable 2FA**. Confirm your current password and click **Continue** to display the QR code and manual setup key for your authenticator app.

![Step 3: Enable 2FA from your Account menu](./images/03-enable-2fa-setup.png)

### 4. Verify your 6-digit code and save recovery codes

Scan the QR code with your authenticator app (or copy the manual key), enter the 6-digit code, and click **Confirm and enable**. Click **Copy codes** to store your one-time **Recovery codes** safely.

![Step 4: Verify your 6-digit code and save recovery codes](./images/04-verify-totp-and-backup-codes.png)

### 5. Require 2FA for all Studio users in Settings

To enforce 2FA across your entire Studio, open **Settings** from the global menu and turn on **Require two-factor authentication (2FA) for all Studio users** under **Studio security**, then click **Save**.

![Step 5: Require 2FA for all Studio users in Settings](./images/05-require-2fa-policy.png)

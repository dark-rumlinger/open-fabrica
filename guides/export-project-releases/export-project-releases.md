# How to use snapshots, staging, and project exports

Learn how to save code snapshots for 1-click rollback, create safe staging copies before promoting changes, and export or import portable .of project packages in Open Fabrica.

## Prerequisites

- Open Fabrica is installed and you have built at least one project.

## Step-by-step guide

### 1. Save a labeled snapshot for 1-click rollback

Open your project and go to **Publish → Releases**.
Use **Snapshots** before making major changes or experimenting with new features. Enter a short label (such as `v1.0 plaza launch`) and click **Save snapshot** to store a restore point you can roll back to in one click.

![Step 1: Save a labeled snapshot for 1-click rollback](./images/01-save-snapshot.png)

### 2. Test safely with a staging copy

Use **Staging** when your project is already live and you want to build or test updates without disrupting visitors.
Click **Create staging** to clone your project into a linked staging workspace, iterate freely, and use **Preview & promote** to push verified updates back to production.

![Step 2: Test safely with a staging copy](./images/02-staging-workflow.png)

### 3. Export or duplicate projects from All projects

Open **All projects** (`/projects`) from the top menu.
Each project row includes quick actions to **Export** a single portable `.of` file (plain or password-protected, with secrets and user data excluded automatically for safe sharing) or **Duplicate** the project locally.

![Step 3: Export or duplicate projects from All projects](./images/03-export-and-duplicate.png)

### 4. Import a shared .of project package

Click **Import** in the top-right header of **All projects** and drop in any `.of` package.
Open Fabrica previews the package metadata, prompts for a password if encrypted, and imports it safely as a paused project so you can inspect it and add any required API keys before going live.

![Step 4: Import a shared .of project package](./images/04-import-package.png)

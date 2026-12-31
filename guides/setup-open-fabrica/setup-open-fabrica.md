# How to set up Open Fabrica

A step-by-step first-run walkthrough covering language selection, creating your local admin account, connecting an AI provider, choosing your model, and launching your workspace.

## Prerequisites

- Download the single `openfabrica` binary for your OS from GitHub Releases.
- Run the binary. It creates a local `data/` folder and opens the admin panel at `http://localhost:5734`.
- Optional: Have an API key ready (for example OpenRouter, Anthropic, OpenAI, or Google Gemini) or Ollama running locally.

## Step-by-step guide

### 1. Choose your language

When Open Fabrica launches for the first time, it opens the setup wizard automatically in your browser.
Pick your preferred interface language from the list and click **Continue**.

![Step 1: Choose your language](./images/01-choose-language.png)

### 2. Enter your display name

Enter your display name (for example, `Alex`) and click **Continue**.
If you are migrating from another machine, you can also click the transfer button below the divider.

![Step 2: Enter your display name](./images/02-enter-name.png)

### 3. Create your local admin account

Create the administrator login for your local Open Fabrica instance:
1. Confirm or edit your **Username** (automatically suggested from your display name).
2. Enter a strong **Password** and confirm it. The live checklist verifies length, uppercase, number, and symbol requirements.
3. Optionally click **Two-factor authentication** to protect your admin panel with an authenticator app.
4. Click **Continue**.

![Step 3: Create your local admin account](./images/03-create-admin-account.png)

> **Tip:** Your credentials stay 100% local on your machine, and Open Fabrica never phones home.

### 4. Choose your AI provider path

Open Fabrica lets you bring your own AI provider with no subscription markup. Choose the option that fits you best:
- **Monthly coding plan:** connect a flat-rate coding subscription.
- **Pay as you go (Cloud API):** use Anthropic Claude, OpenAI, Google Gemini, OpenRouter, and more.
- **Local or network (Free):** run 100% offline with Ollama or `llama.cpp`.

![Step 4: Choose your AI provider path](./images/04-choose-ai-path.png)

### 5. Connect your cloud AI provider

Select your AI provider from the **Choose a provider** dropdown (in this example, **OpenRouter**), paste your API key into the masked input, and click **Connect** to sync available models.

Don't have a key handy yet? You can also click **Skip for now** and add an AI provider later under **AI Providers**.

![Step 5: Connect your cloud AI provider](./images/05-connect-provider.png)

> **Tip:** All API keys are encrypted at rest inside your local Open Fabrica database.

### 6. Pick your default model

Open Fabrica automatically loads the models available on your provider.
Use the search box to filter the list (for example, `DeepSeek: DeepSeek V4.1 Flash 1214`), confirm the selection, and click **Continue**.

![Step 6: Pick your default model](./images/06-pick-model.png)

### 7. Launch your workspace

Once setup completes, Open Fabrica redirects you straight to the **New project** workspace.
Describe what you want to build in plain language, and Open Fabrica will plan, build, test, and serve your project automatically.

![Step 7: Launch your workspace](./images/07-workspace-ready.png)

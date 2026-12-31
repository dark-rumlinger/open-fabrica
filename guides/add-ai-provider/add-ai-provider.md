# How to add an AI provider

Learn how to connect an AI provider in Open Fabrica, sync its available models, search for a specific model, and set it as your default.

## Prerequisites

- Open Fabrica is installed and you have completed the initial setup wizard.
- An API key from your preferred AI provider (for example OpenRouter, Anthropic, OpenAI, or Google Gemini) or a local server URL for Ollama or `llama.cpp`.

## Step-by-step guide

### 1. Open the AI providers hub

Navigate to **AI providers** (`/providers`) from the admin menu.
Providers are grouped into dedicated categories (such as **Chat & code**, **Images**, **Video**, **Stock photos**, **Web search**, and **Audio**). Click the **Chat & code** card to manage your language models.

![Step 1: Open the AI providers hub](./images/01-providers-hub.png)

### 2. Choose an AI provider

The **Chat & code** page lists all built-in cloud and local providers.
Find the provider you want to use (in this example, **OpenRouter**) and click **Connect**.

![Step 2: Choose an AI provider](./images/02-pick-provider.png)

### 3. Paste your API key and test connection

In the **Edit provider** dialog:
1. Paste your **API key** into the masked input field (keys are encrypted at rest in your local database).
2. Click **Test connection** to verify your credentials before saving.
3. Click **Save** to activate the provider.

![Step 3: Paste your API key and test connection](./images/03-enter-api-key.png)

> **Tip:** For local Ollama or llama.cpp servers on your home network, no API key is required. Just enter the server's base URL.

### 4. Sync and open available models

Once your provider is connected, click **Sync all** in the top-right header to fetch its latest model catalog, then click **Models** on the provider row to open the model drawer.

![Step 4: Sync and open available models](./images/04-sync-and-open-models.png)

### 5. Search for a model and set it as default

Inside the **Models** drawer:
1. Type a model name into the search bar (for example, `DeepSeek: DeepSeek V4.1 Flash 1214`).
2. Click the **Set as default** checkmark button on the matching row to activate it for your projects.

![Step 5: Search for a model and set it as default](./images/05-select-model.png)

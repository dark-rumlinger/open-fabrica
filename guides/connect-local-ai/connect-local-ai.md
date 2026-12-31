# How to run free local AI with Ollama

Learn how to connect a local or home-network Ollama server in Open Fabrica, test the connection, sync your installed models, and set Gemma 4 as your default offline AI provider.

## Prerequisites

- Open Fabrica is installed and you have completed the initial setup wizard.
- Ollama is installed and running locally (from `ollama.com`) with at least one model pulled (for example, `ollama pull gemma4:12b`).

## Step-by-step guide

### 1. Locate Ollama under AI providers

Navigate to **AI providers → Chat & code** (`/providers/llm`).
Both **Ollama** and **llama.cpp** are built in and start disabled by default. Click **Edit** on the **Ollama** row to configure and enable it.

![Step 1: Locate Ollama under AI providers](./images/01-find-ollama.png)

### 2. Enable Ollama and test the connection

In the **Edit provider** dialog:
1. Confirm the **Base URL** (`http://localhost:11434/v1` for this machine, or `http://<host-ip>:11434/v1` for another computer on your home network).
2. Leave the optional API key blank for standard local Ollama.
3. Toggle **Enabled** on and click **Test connection** to verify `Connection OK`.
4. Click **Save**.

![Step 2: Enable Ollama and test the connection](./images/02-enable-ollama.png)

> **Tip:** Running Ollama on another machine on your LAN? Start it with `OLLAMA_HOST=0.0.0.0` and `OLLAMA_NUM_PARALLEL=1`. You can also tune `OPENFABRICA_OLLAMA_NUM_CTX` (e.g. `16384`) and `OPENFABRICA_OLLAMA_KEEP_ALIVE` for faster prompt-cache reuse.

### 3. Sync your installed Ollama models

Click **Sync all** in the top-right header to pull the list of models currently installed in Ollama, then click **Models** on the **Ollama** row to browse them.

![Step 3: Sync your installed Ollama models](./images/03-sync-local-models.png)

### 4. Set Gemma 4 as your default local model

Inside the **Models** drawer, type `gemma4:12b` into the search bar and click the **Set as default** checkmark button on the matching row.

![Step 4: Set Gemma 4 as your default local model](./images/04-pick-gemma4-default.png)

### 5. Ready to build offline in New project

Return to **New project** (`/new`) and expand **Advanced settings** to confirm **Ollama** and **gemma4:12b** are selected under **Model**. Everything now runs privately on your own hardware.

![Step 5: Ready to build offline in New project](./images/05-verify-in-composer.png)

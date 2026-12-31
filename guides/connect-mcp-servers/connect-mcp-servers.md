# How to connect to MCP servers (Blender example)

Learn how to connect external MCP servers such as Blender to Open Fabrica over local stdio or Streamable HTTP, discover available tools, and make them available during project builds.

## Step-by-step guide

### 1. Open MCP servers from the menu

From the main screen, open the global menu in the top right and select **MCP servers**. This page lists every external tool server connected to Open Fabrica. Click **Add MCP server** to add a new connection.

![Step 1: Open MCP servers from the menu](./images/01-open-mcp-servers.png)

### 2. Name the server and choose Local stdio

In the **Add MCP server** dialog:
1. Enter a short **Server name** (`blender`) and a helpful **Description**.
2. Choose **Streamable HTTP** for remote or LAN MCP endpoints, or **Local stdio (desktop)** for local desktop tools like Blender MCP.

![Step 2: Name the server and choose Local stdio](./images/02-configure-blender-transport.png)

### 3. Enter the command, arguments, and build access

Configure the local command and permissions:
1. Enter `uvx` under **Command** and `blender-mcp` under **Arguments**.
2. Optionally restrict specific tools using **Tool allowlist**, and keep **Allow in project builds** and **Enabled** switched on.
3. Click **Add MCP server** to save.

![Step 3: Enter the command, arguments, and build access](./images/03-enter-command-and-save.png)

### 4. Test the connection and discover tools

Click **Test & discover** on the `blender` card. Open Fabrica connects to the MCP server, shows a green **Connected** badge, and displays all discovered tools as chips on the card.

![Step 4: Test the connection and discover tools](./images/04-test-and-discover.png)

### 5. Manage and use your MCP server in projects

Once **Connected** and **Builds** badges appear, Open Fabrica can use those tools during project builds. Use **Edit**, **Disable**, or **Delete** on the card whenever you want to adjust or pause a server.

![Step 5: Manage and use your MCP server in projects](./images/05-ready-for-builds.png)

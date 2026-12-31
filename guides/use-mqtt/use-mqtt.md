# How to use MQTT in Open Fabrica

Learn what MQTT is used for, how to turn on Open Fabrica's built-in MQTT broker, register devices, publish test sensor messages to the live stream, and bridge to smart-home systems like Zigbee2MQTT, Tasmota, Shelly, or ESPHome.

## Step-by-step guide

### 1. Open MQTT and enable the built-in broker

Open your project from **Select project**, switch to the **Connect** tab, and select **MQTT** in the left rail. Click **Enable MQTT** to start the project's built-in MQTT broker with no external Mosquitto server required.

![Step 1: Open MQTT and enable the built-in broker](./images/01-open-and-enable-mqtt.png)

### 2. Register a device and copy its connection kit

Click **Add Device**, enter a friendly name (for example, `Greenhouse ESP32`), and save. Open Fabrica generates a one-time **device token** and connection details so your device can authenticate securely.

![Step 2: Register a device and copy its connection kit](./images/02-register-mqtt-device.png)

### 3. Publish a test message to the Live Topic Stream

Close the connection kit, expand **Test Publisher**, click a sample chip such as **Temperature reading**, and click **Publish**. Watch the live JSON message appear instantly in the **Live Topic Stream** below.

![Step 3: Publish a test message to the Live Topic Stream](./images/03-test-publisher-and-stream.png)

### 4. Bridge to smart-home brokers

Under **Network bridges**, click **Add Bridge** to link your project to an existing smart-home broker using one-click presets for **Zigbee2MQTT**, **Tasmota**, **Shelly**, **ESPHome**, **Frigate NVR**, or a **Custom** broker.

![Step 4: Bridge to smart-home brokers](./images/04-explore-bridge-presets.png)

### 5. Message rules and broker settings

Use **Message rules** to store incoming MQTT messages in your project's database tables automatically, and click **Settings** in the header to manage anonymous access, max clients, and topic wildcard permissions.

![Step 5: Message rules and broker settings](./images/05-rules-and-settings.png)

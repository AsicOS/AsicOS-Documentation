# Connect your first miner to AsicOS Live

[All guides](../README.md) / AsicOS Live and MinerLink

**You need** an Android 8.0 or later device at the mining site, internet access, a supported miner and an [AsicOS Live account](https://live.asicos.net/). The Android device acts as a gateway. Use a device that can stay on the miner network when you leave.

## 1. Check the miner locally

Open the miner’s local dashboard from the site network. Note its exact model, firmware version and current hashrate. Check the [compatibility guide](https://asicos.net/supported-miners-firmware/). Supported stock firmware can be monitored without flashing custom firmware.

## 2. Pair the Android device

1. [Verify the MinerLink download](verify-download.md) and install it on your Android device.
2. Connect the device to Wi-Fi that can reach the miner. A guest network may isolate devices.
3. Sign in at [live.asicos.net](https://live.asicos.net/) and locate your account API key. Enter it in MinerLink on your own device. Check the username returned by the app before continuing.
4. Use miner discovery and select one miner you recognize. Start monitoring and keep the gateway connected.

## 3. Verify the connection

Open AsicOS Live. Confirm the gateway belongs to your account, then open the miner and check that its last update time advances. Compare hashrate over the same time window on both dashboards.

To test remote viewing, open AsicOS Live on a second device using another internet connection. Leave the gateway on the site Wi-Fi. You do not need to expose the miner’s local dashboard to the internet.

![Example of three connected miners with temperatures, power and hashrate](https://raw.githubusercontent.com/AsicOS/AsicOS/main/assets/fleet.webp)

[Read the fleet view](fleet-view.md) to understand the columns. Your readings will differ from this example.

**Still empty?** Follow the [connection checklist](troubleshooting.md). Once the first miner reports correctly, review [monitoring costs](billing.md) before adding more devices.

# Read the AsicOS Live fleet view

[All guides](../README.md) / [Connect your first miner](first-miner.md)

![Example fleet view with network addresses removed](https://raw.githubusercontent.com/AsicOS/AsicOS/main/assets/fleet.webp)

This example shows three connected miners. Network addresses have been removed. The values illustrate the layout and are not performance targets.

## Read one row from left to right

| Field | What to check |
| --- | --- |
| Miner and status | Match the model and firmware to the machine you selected. Confirm that the latest report is recent. |
| Hashrate | Compare the same time window and units on the local miner. A brief change after startup may affect a short average. |
| Power | Check the unit before comparing machines. The reported value can differ from a separate wall meter. |
| Temperature | Identify the sensor labels in the detailed dashboard. Inlet, outlet and chip temperatures are different measurements. |
| Cooling | Compare similar cooling systems. An immersion setup can report a cooling mode where an air-cooled miner shows fan speeds. |
| Uptime | Check how long the miner has been running. Uptime and the age of its last report answer different questions. |

## One row stops updating

Compare it with another miner on the same gateway. If the other machine is reporting normally, check the first miner locally. If every row is stale, check the gateway and connectivity first.

[Open the troubleshooting checklist](troubleshooting.md) · [Check firmware compatibility](https://asicos.net/supported-miners-firmware/)

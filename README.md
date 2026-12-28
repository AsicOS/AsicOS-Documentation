[![AsicOS mining technology](https://raw.githubusercontent.com/AsicOS/AsicOS/main/assets/asicos-banner.webp)](https://asicos.net/)

# AsicOS Documentation

User guides for ASIC miner operators. Start with one miner and confirm its readings before adding a fleet.

**[Connect your first miner](guides/first-miner.md)** · [Check a download](guides/verify-download.md) · [Troubleshoot a connection](guides/troubleshooting.md)

## How monitoring works

```mermaid
flowchart LR
    A["ASIC miners"] -->|Local network| B["MinerLink on Android"]
    B -->|Internet| C["AsicOS Live"]
    C --> D["Your browser"]
    style A fill:#111c32,color:#ffffff,stroke:#36d6ff
    style B fill:#111c32,color:#ffffff,stroke:#ff6199
    style C fill:#111c32,color:#ffffff,stroke:#36d6ff
    style D fill:#111c32,color:#ffffff,stroke:#38dec8
```

The Android device stays on the mining site’s network. Open the dashboard from a second device when you are away.

## Choose the right tool

| What do you need to do? | Start here |
| --- | --- |
| Check hashrate and temperatures away from the site | [AsicOS Live and MinerLink](guides/first-miner.md) |
| Find an Antminer IP address or check pool settings on Wi-Fi | [AsicOS Toolbox](guides/toolbox.md) |
| Check which readings and controls a miner supports | [Model and firmware guide](https://asicos.net/supported-miners-firmware/) |
| Estimate the cost of monitoring several miners | [Billing examples](guides/billing.md) |
| Check official release files and report a security concern | [Download verification](guides/verify-download.md) |

## Before you sign up

The [AsicOS Live overview](https://asicos.net/live/) shows an example dashboard. A new account starts without miners. To see your own readings, connect a gateway at the mining site and add a supported miner. The [firmware demo](https://asicos.net/firmware-demo/) is a separate simulation.

## Get help

[Announcements](https://github.com/AsicOS/AsicOS-Documentation/discussions/1) · [Community discussions](https://github.com/AsicOS/AsicOS-Documentation/discussions)

[Read the fleet dashboard](guides/fleet-view.md)

Use [AsicOS Support](https://asicos.net/contact/) for account, device and billing questions. For a security report, follow the [Trust Center](https://asicos.net/trust/) instructions. Never post credentials, API keys, payment references or unredacted logs in public issues.

[About AsicOS](https://asicos.net/about/) · [Privacy](https://asicos.net/privacy-policy/) · [Website terms](https://asicos.net/terms-of-use/) · [Official releases](https://github.com/AsicOS/Releases/releases)

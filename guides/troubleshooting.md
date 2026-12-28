# Troubleshoot monitoring

[All guides](../README.md) / AsicOS Live

Start with the last update time. An old reading describes the last report received. It cannot establish whether the miner is currently hashing.

| Symptom | Check first | Next step |
| --- | --- | --- |
| New account, empty dashboard | Has a gateway been paired? | [Connect one miner](first-miner.md) and confirm the account name. |
| Gateway visible, no miners | Can the Android device reach the local miner network? | Check Wi-Fi isolation and try discovery again. |
| All readings stopped together | Check gateway power, internet access and app monitoring status. | Check Android background restrictions and your [service balance](billing.md). |
| One miner looks offline | Compare its local dashboard with the last remote timestamp. | Check whether its local IP changed using [Toolbox](toolbox.md). |
| Hashrate differs | Compare units and averaging windows. | For example, 100,000 GH/s equals 100 TH/s. Compare again after both readings refresh. |
| Missing temperature or fan reading | Check the exact sensor label and cooling type locally. | Confirm that the firmware reports this sensor. A blank value does not mean zero. |
| Readings work but controls are missing | Check model, firmware and permissions. | Review [compatibility](https://asicos.net/supported-miners-firmware/) before changing anything. |

## When to contact support

If the issue persists, send the model, firmware version, app version, time zone and last successful update through [private support](https://asicos.net/contact/). Explain whether one miner or the entire site is affected. Do not restart a working fleet just to test a dashboard issue.

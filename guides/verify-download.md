# Verify a MinerLink download

[All guides](../README.md) / Downloads and security

## Get the correct file

1. Open the [official MinerLink download section](https://asicos.net/minerlink/#minerlink-download). Check the version and minimum Android requirement.
2. Compare the version with the [AsicOS release listing](https://github.com/AsicOS/Releases/releases). Choose the Android APK for that version. The checksum file is for verification, not installation.
3. Open **Technical & Security Details** on the product page to find the expected SHA-256 fingerprint. Match the version before comparing fingerprints.

## Compare the fingerprint on Windows

Open PowerShell in the folder containing the downloaded file. If the filename differs, substitute its actual name.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\AsicOS-MinerLink.apk"
```

Compare all 64 characters in the Hash field. Uppercase and lowercase letters are equivalent. A match confirms that the bytes correspond to the published fingerprint. It does not independently establish that an app is safe.

**If the fingerprint differs or Android displays a security warning**, stop installation. Keep device protections enabled. Confirm the download source and contact [AsicOS Support](https://asicos.net/contact/) with the version and warning text.

## Report a concern privately

Follow the [Trust Center](https://asicos.net/trust/) reporting instructions. Remove secrets, network addresses and personal information from screenshots. Never include your account API key or miner password.

[Next: connect your first miner](first-miner.md)
